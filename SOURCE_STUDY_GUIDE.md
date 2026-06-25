# Obscura 源码研究指南

> 本文档面向想要深入研究 Obscura 源码的开发者，梳理项目整体架构、各模块职责、核心实现思路，并给出一条推荐的阅读路线。

## 一、项目是什么

**Obscura** 是一个用 **Rust** 编写的轻量级**无头浏览器引擎**，定位是「为 AI Agent 和网页爬虫设计的 headless Chrome 替代品」。它的关键特点：

- 内嵌 **V8**（通过 `deno_core`）运行真实 JavaScript，但**不依赖 Chrome、不依赖 Node.js**。
- 自己实现了一套 **DOM 树**和大量 **Web API**（document/window/navigator/fetch/XHR/indexedDB…）。
- 实现了 **Chrome DevTools Protocol (CDP)**，因此可以作为 Puppeteer / Playwright 的后端直接连接。
- 内置 **反检测（stealth）**和**追踪器拦截**能力。
- 体积小、内存低（~30MB vs Chrome 200MB+）、启动快。

一句话概括其本质：**用 Rust 重写了「网络层 + HTML 解析 + DOM + JS 运行时 + CDP 协议」这一整条浏览器渲染链路（但不做像素级渲染/排版）**。

## 二、整体架构

项目是一个 Cargo **workspace**，包含 8 个 crate，遵循严格的**分层依赖**原则（上层调用下层，同层之间不互相调用）。

```
┌──────────────────────────────────────────────────────────┐
│  入口层                                                     │
│  obscura-cli   命令行入口 (fetch/serve/scrape/mcp)          │
│  obscura-mcp   Model Context Protocol 服务器 (给 AI Agent)  │
│  obscura       可嵌入的 Rust 库 API (Browser/Page/Element)  │
├──────────────────────────────────────────────────────────┤
│  协议层                                                     │
│  obscura-cdp   Chrome DevTools Protocol 服务器              │
│                (WebSocket / dispatch / 各 domain 处理器)    │
├──────────────────────────────────────────────────────────┤
│  浏览器核心层                                               │
│  obscura-browser  Page 类型 / 导航 / 生命周期事件           │
├──────────────────────────────────────────────────────────┤
│  基础能力层                                                 │
│  obscura-js    V8 运行时 (deno_core) + bootstrap.js + ops   │
│  obscura-dom   DOM 树实现 + CSS 选择器 + 序列化              │
│  obscura-net   HTTP 客户端 / stealth 客户端 / Cookie /      │
│                robots 缓存 / 追踪器黑名单                    │
└──────────────────────────────────────────────────────────┘
```

各 crate 代码规模（src 目录行数，约 2 万行）：

| Crate | 行数 | 角色 |
|-------|------|------|
| obscura-cdp | ~5300 | CDP 协议实现（最大） |
| obscura-js | ~4200 | V8 运行时与 Web API 桥接 |
| obscura-net | ~2300 | 网络层 |
| obscura-dom | ~2200 | DOM 树与选择器 |
| obscura-mcp | ~2100 | MCP 服务器 |
| obscura-browser | ~1900 | 浏览器核心（Page） |
| obscura-cli | ~1900 | 命令行 |
| obscura | ~450 | 嵌入式库门面 |

## 三、核心数据流（必须理解）

以 Puppeteer 发起一次 `page.goto(url)` 为例，完整调用链：

```
CDP 客户端 (Puppeteer/Playwright)
        │ WebSocket 帧
        ▼
obscura-cdp/server.rs          接受连接，按 sessionId 路由
        │
        ▼
obscura-cdp/dispatch.rs        方法路由器，获取全局 v8_lock，
        │                       并用 cdp_watchdog 包住每条命令
        ▼
obscura-cdp/domains/page.rs    Page.navigate 处理器
        │
        ▼
obscura-browser/page.rs        navigate_with_wait(_post)
        │
        ├──► obscura-net/client.rs     HTTP 抓取
        ├──► obscura-dom/tree.rs       把 HTML 解析进 DOM 树
        └──► obscura-js/runtime.rs     执行内联脚本
                  │
                  └──► bootstrap.js + ops.rs   DOM 绑定 (op_dom)
```

处理过程中，dispatcher 会把 CDP 事件（`Network.requestWillBeSent`、`Page.frameNavigated`、`Page.lifecycleEvent` 等）通过同一个 WebSocket 推回客户端。

## 四、三个最关键的设计决策

理解这三点，就理解了整个引擎的「骨架」：

### 1. 单 V8 isolate + 全局锁串行化

- **一个进程内所有页面共享同一个 V8 isolate**，且 isolate 是单线程的（V8 是 `!Send`）。
- `obscura_js::v8_lock::global()` 是一个 `tokio::sync::Mutex`，**串行化所有 V8 操作**。任何要跑 JS 的处理器必须先拿锁：
  ```rust
  let _guard = obscura_js::v8_lock::global().lock().await;
  page.evaluate(expr).await
  ```
- 所有异步基于 `tokio` 的 `LocalSet`（因为 V8 不能跨线程）。
- 为了不让长任务（导航、eval）阻塞 dispatcher，`server.rs` 的 `process_with_interception` 把工作 spawn 到 `LocalSet`，让 dispatcher 立刻返回去处理其他 CDP 消息——这就是为什么多个客户端并发 `newPage` 能立即返回。

### 2. 看门狗（watchdog）保证健壮性

「一个页面不能拖垮/卡死整个进程」，因为 `tokio::time::timeout` **无法抢占同步运行的 V8 代码**，所以需要从**另一个线程**强制终止 isolate：

- `obscura-js/runtime.rs` 的 `spawn_watchdog` / `arm_watchdog` / `run_event_loop_bounded`：当同步工作超预算时，由独立线程调用 `handle.terminate_execution()` 终止 isolate。用于限制加载后的 settle、导航事件循环泵、`--eval`。
- `obscura-js/cdp_watchdog.rs`：一个共享看门狗，dispatcher 在每条 CDP 命令周围 arm 它，防止失控页面占着 V8 锁拖垮其他 session（`OBSCURA_CDP_COMMAND_TIMEOUT_MS` 可调）。
- `op_dom` 用 `catch_unwind` 包裹：DOM op panic 时降级成返回 null，而不是穿过 V8 的 FFI 边界 abort 进程（这也是 `Cargo.toml` 里 `panic = "unwind"` 必须保留的原因）。
- `obscura-dom/tree.rs` 拒绝会导致树遍历死循环的循环重挂载（cyclic reparenting）。

### 3. 窄的 JS ↔ Rust 桥接边界

- `obscura-js/js/bootstrap.js` 用 JS 提供浏览器全局对象（document、window、navigator、fetch、observers…）。
- `obscura-js/src/ops.rs` 注册 Rust ops，bootstrap 通过它们触发副作用：
  ```js
  Deno.core.ops.op_dom('insert_before', parentNid, refNid, newNid);
  ```
- **所有 DOM 操作都走唯一的 `op_dom` 入口**，刻意保持 JS/Rust 边界狭窄。

## 五、各模块详解

### obscura-net —— 网络层（最底层）
`crates/obscura-net/src/`
- `client.rs`（~700 行）：`ObscuraHttpClient`，基于 `reqwest`。负责 fetch / post_form / 任意方法请求，跟踪活跃请求数（`is_network_idle` 给 `networkidle0/2` 用），管理 UA 和额外头。
- `cookies.rs`（~800 行）：自实现的 `CookieJar`（**不用 reqwest 的 cookie store**，见 Cargo.toml 注释，避免编译坑），处理 Set-Cookie、域/路径匹配、持久化。
- `wreq_client.rs`：stealth 模式专用客户端，**随机化 TLS ClientHello 和密码套件顺序**以模拟真实浏览器指纹。
- `blocklist.rs` + `pgl_domains.txt`：3500+ 追踪器域名黑名单，stealth 下在请求出站前拦截。
- `robots.rs`：robots.txt 缓存与解析（`--obey-robots`）。
- `encoding.rs`：字符编码检测与解码（UTF-8/EUC-JP 等）。
- `interceptor.rs`：请求拦截钩子。
- **安全点**：`is_forbidden_ip` / `env_allows_private_network` 默认阻断对 loopback / RFC1918 / link-local 的访问（防 SSRF）。

### obscura-dom —— DOM 树
`crates/obscura-dom/src/`
- `tree.rs`（~940 行）：核心。`DomTree` 用 **arena/索引（`NodeId(u32)`）**存放节点，`Node`/`NodeData`（Document/Element/Text…）。提供 append_child、insert_before、detach、remove、children、descendants 等，并防止循环重挂载。
- `selector.rs`（~750 行）：CSS 选择器匹配（基于 `selectors`/`cssparser` crate），实现 querySelector/All。
- `tree_sink.rs`：实现 `html5ever` 的 `TreeSink`，把 HTML 解析流式构建进 `DomTree`。
- `serialize.rs`：把 DOM 树序列化回 HTML（getOuterHTML 等）。

### obscura-js —— V8 运行时与 Web API（引擎的大脑）
`crates/obscura-js/src/`
- `runtime.rs`（~2500 行，最核心文件之一）：`ObscuraJsRuntime` 封装 `deno_core::JsRuntime`。
  - 通过 `include_bytes!` 加载**启动快照**（`OBSCURA_SNAPSHOT_PATH`，由 `build.rs` 预编译 bootstrap.js 生成 → 启动快）。
  - 提供 evaluate / evaluate_for_cdp / call_function_on_for_cdp、`run_event_loop_bounded`、看门狗 arm/disarm、对象存储（RemoteObject 给 CDP 用）。
- `ops.rs`（~1300 行）：所有 `#[op2]` Rust ops。重点：
  - `op_dom`（统一 DOM 操作入口，含 catch_unwind）—— query_selector / get_attribute / set_attribute / insert_before / create_element…
  - `op_fetch_url`（脚本 fetch/XHR 的实际网络出口，超时受限）、`op_navigate`、`op_set_cookie`/`op_get_cookies`、`op_console_msg`、crypto（`op_subtle_digest`）、URL/编码相关 ops。
  - `build_extension()` 注册所有 op。
- `js/bootstrap.js`：用 JS 写的浏览器环境垫片（globals）。
- `module_loader.rs`：ES module 动态 import 加载（可走代理）。
- `markdown.rs`：DOM → Markdown 转换（CDP 的 `LP.getMarkdown`、CLI `--dump markdown`）。
- `cdp_watchdog.rs` / `v8_lock.rs` / `v8_flags.rs`：见上文「健壮性」与「单 isolate」。

### obscura-browser —— 浏览器核心
`crates/obscura-browser/src/`
- `page.rs`（~1600 行，最核心文件之一）：`Page` 结构体，把 DOM + JS runtime + HTTP client + 生命周期粘在一起。
  - 核心方法 `navigate_with_wait_post_inner`：抓取 → 解析 HTML → 跑内联脚本 → 处理 JS 触发的导航链（最多 10 次重定向）→ 等待到指定生命周期级别。
  - 整个导航有 30s 硬上限（`OBSCURA_NAV_TIMEOUT_MS`）防止占锁过久。
  - `settle()`：导航后泵 JS 事件循环让 timer / microtask / 异步 fetch 完成。
  - `evaluate_for_cdp` / `call_function_on_for_cdp`：服务 CDP 的 Runtime domain。
  - 安全：`cross_scheme_to_file`/`subresource_allowed` 实施同源/子资源策略。
- `lifecycle.rs`：生命周期状态机 `init → commit → domcontentloaded → load → networkidle2 → networkidle0`，`waitUntil` 阻塞到对应级别。
- `context.rs`：`BrowserContext`（共享 HTTP client、cookie jar、配置；对应 CDP 的 BrowserContext）。
- `profiles.rs`：UA / 指纹画像。

### obscura-cdp —— CDP 协议服务器
`crates/obscura-cdp/src/`
- `server.rs`（~970 行）：WebSocket 服务器（`tokio-tungstenite`），接受连接、按 sessionId 路由、`process_with_interception` 把长任务 spawn 出去。
- `dispatch.rs`（~560 行）：`CdpContext`（持有 pages、sessions、preload scripts、isolated worlds、fetch 拦截状态等）+ 方法路由器，拿 v8_lock、arm cdp_watchdog。
- `domains/`：各 CDP domain 处理器，一一对应 Chrome 的协议：
  - `page.rs`（~660，navigate / getFrameTree / addScriptToEvaluateOnNewDocument / lifecycleEvents）
  - `runtime.rs`（~530，evaluate / callFunctionOn / getProperties / addBinding）
  - `dom.rs`、`network.rs`、`fetch.rs`（实时请求拦截：continueRequest/fulfillRequest/failRequest）、`target.rs`（createTarget/createBrowserContext…）、`input.rs`（鼠标键盘事件）、`storage.rs`、`browser.rs`、`accessibility.rs`、`domsnapshot.rs`、`lp.rs`（getMarkdown）。
- `cookie_params.rs` / `types.rs`（CdpRequest/Response/Event）/ `util.rs`。
- session 模型：sessionId 形如 `"{targetId}-session"`，dispatcher 据此路由到对应 Page。

### obscura-cli —— 命令行入口
`crates/obscura-cli/src/`
- `main.rs`（~1700 行）：用 `clap` 定义 4 个子命令：
  - `fetch <url>`：抓取并渲染单页，支持 `--dump html|text|links|markdown|assets|original`、`--eval`、`--wait-until`、`--selector`、`--timeout` 等。
  - `serve --port`：启动 CDP WebSocket 服务器（给 Puppeteer/Playwright 连）。
  - `scrape <url...>`：多 worker 进程并行抓取（`--concurrency`）。
  - `mcp`：启动 MCP 服务器。
  - 全局选项：`--proxy`、`--stealth`、`--user-agent`、`--storage-dir`、`--v8-flags`、`--allow-private-network`。
- `worker.rs`：`scrape` 用的子进程 worker（独立进程隔离，崩溃不影响主控）。

### obscura-mcp —— MCP 服务器
`crates/obscura-mcp/src/`
- `lib.rs`（~1700 行）：实现 Model Context Protocol，把浏览器能力暴露成 AI Agent 可调用的工具：`browser_navigate`、`browser_snapshot`、`browser_click`、`browser_fill`、`browser_type`、`browser_evaluate`、`browser_wait_for`、`browser_network_requests`、`browser_console_messages`、`browser_close` 等。
- `http.rs`：HTTP transport（`obscura mcp --http`）；默认是 stdio transport（给 Claude Desktop）。

### obscura —— 可嵌入的 Rust 库
`crates/obscura/src/`
- 对外门面 API：`browser.rs`（Browser）、`page.rs`（Page）、`cookie.rs`（CookieStore）、`config.rs`、`error.rs`。
- 让别的 Rust 程序把 Obscura 当库用，参考 `crates/obscura/examples/basic.rs`。

## 六、推荐的源码阅读路线

按这个顺序读，能从「能跑通」到「理解骨架」再到「读懂细节」：

**第 0 步：先读文档**
- `docs/Architecture-overview.md`（架构总览，最重要）
- `docs/Adding-a-CDP-method-or-Web-API.md`（通过「如何加一个 API」反向理解 JS↔Rust↔CDP 三层如何串联）
- `README.md`（功能与 CLI 全貌）

**第 1 步：从 CLI 入口顺着主干走（理解一次 fetch 的全过程）**
1. `obscura-cli/src/main.rs` 的 `Fetch` 分支 → 看它如何构造 `Page` 并调用 `navigate`。
2. `obscura-browser/src/page.rs`：`navigate_with_wait_post` → `navigate_with_wait_post_inner`（导航主流程）→ `settle`。
3. 跟进它调用的三条腿：
   - `obscura-net/src/client.rs` 的 `fetch`
   - `obscura-dom/src/tree_sink.rs` + `tree.rs`（HTML 如何变成树）
   - `obscura-js/src/runtime.rs` 的 evaluate / 事件循环

**第 2 步：理解 JS↔Rust 桥（引擎的灵魂）**
4. `obscura-js/src/ops.rs`：重点读 `op_dom`、`op_fetch_url`、`build_extension`。
5. `obscura-js/js/bootstrap.js`：看 document/window/fetch 这些 API 怎么用 JS 写、怎么调 op。
6. 对照 `obscura-dom/src/tree.rs` 看 op_dom 背后的真实数据结构。

**第 3 步：理解 CDP 服务（Puppeteer 怎么连进来）**
7. `obscura-cdp/src/server.rs`（WebSocket 接入、并发模型）
8. `obscura-cdp/src/dispatch.rs`（路由 + 锁 + 看门狗）
9. `obscura-cdp/src/domains/page.rs` 和 `runtime.rs`（最常用的两个 domain）

**第 4 步：理解健壮性与并发（项目最精彩的工程部分）**
10. `obscura-js/src/v8_lock.rs`、`runtime.rs` 里的 `spawn_watchdog`/`run_event_loop_bounded`、`cdp_watchdog.rs`。
11. 回头看 `server.rs` 的 `process_with_interception` 如何 spawn 长任务保持并发。

**第 5 步：按兴趣读外围**
- 反检测：`obscura-net/src/wreq_client.rs` + `blocklist.rs` + bootstrap.js 里指纹相关 shim。
- MCP：`obscura-mcp/src/lib.rs`。
- 嵌入库：`crates/obscura/` + `examples/basic.rs`。
- 各 crate 的 `tests/` 目录有很好的行为示例（如 `cdp_click_submit_parity.rs`、`concurrent_navigations.rs`）。

## 七、阅读时要记住的几条「项目公约」

1. **一层一个 crate，跨 crate 调用只向下不横向。**
2. **所有 async 都是 tokio + LocalSet**（因为 V8 `!Send`）。
3. **所有 DOM 操作都走 `op_dom`**，保持 JS/Rust 边界狭窄。
4. **`panic = "unwind"` 不能改**：ops 用 `catch_unwind` 把 panic 降级成错误返回，避免穿过 V8 FFI abort 进程。
5. 很多设计点旁边有指向 GitHub issue 的注释（如 `#4` SSRF、`#248` eval+dump、`#192` context id），读注释能快速理解「为什么这么写」。

## 八、关键环境变量（调试时有用）

| 变量 | 作用 |
|------|------|
| `OBSCURA_NAV_TIMEOUT_MS` | 单次导航硬上限（默认 30000） |
| `OBSCURA_CDP_COMMAND_TIMEOUT_MS` | 每条 CDP 命令看门狗预算 |
| `OBSCURA_FETCH_TIMEOUT_MS` | 脚本 fetch/XHR/模块加载超时 |
| `OBSCURA_ALLOW_PRIVATE_NETWORK` | 允许访问内网/loopback（默认禁，防 SSRF） |
| `OBSCURA_GEOLOCATION` | `"lat,lon"`，对齐 navigator.geolocation 与出口 IP |

更完整的列表见 `docs/Environment-variables.md`。

---

*本文档基于对 workspace 各 crate 源码与 `docs/` 的通读整理，可作为深入研究的起点。具体实现以源码为准。*
