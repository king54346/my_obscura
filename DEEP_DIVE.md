# Obscura 核心模块深度剖析

> 本文是 `SOURCE_STUDY_GUIDE.md` 的进阶篇，针对四个最核心模块做源码级深入讲解：
> **① JS↔Rust 桥接 ② CDP 并发模型 ③ 反检测 stealth ④ 导航主流程**。
> 每节都给出关键代码位置（`文件:行号`）、设计动机、踩坑记录（很多对应 GitHub issue）。

---

# ① JS ↔ Rust 桥接（引擎的灵魂）

整个引擎的核心矛盾是：**JS 代码（页面脚本 + bootstrap.js）运行在 V8 里，而真实的状态（DOM 树、Cookie、网络）在 Rust 里**。两边通过 `deno_core` 的 op 机制通信。

## 1.1 分层结构

```
页面脚本 (页面自带的 <script>)
        │ 调用标准 Web API
        ▼
bootstrap.js   用纯 JS 实现的浏览器环境垫片 (7300+ 行)
        │ Deno.core.ops.op_xxx(...)
        ▼
ops.rs         #[op2] 标注的 Rust 函数，执行真正的副作用
        │
        ▼
obscura-dom / obscura-net    真实的 DOM 树 / 网络
```

- JS 侧：`crates/obscura-js/js/bootstrap.js` —— 提供 `document`、`window`、`navigator`、`fetch`、`XMLHttpRequest`、observers、`indexedDB` 等全局对象。这些对象的方法最终都转成对 Rust op 的调用。
- Rust 侧：`crates/obscura-js/src/ops.rs` —— 用 `#[op2]` 宏注册的函数，在 `build_extension()` 里登记。

## 1.2 唯一的 DOM 入口：`op_dom`

整个项目最重要的桥接设计：**所有 DOM 读写只走一个 op —— `op_dom`**，以「命令字符串 + 两个参数」的形式复用。
`crates/obscura-js/src/ops.rs:114`

```rust
#[op2]
#[string]
fn op_dom(state: &OpState, #[string] cmd: String,
          #[string] arg1: String, #[string] arg2: String) -> String {
    std::panic::catch_unwind(std::panic::AssertUnwindSafe(move || {
        op_dom_inner(state, cmd, arg1, arg2)
    }))
    .unwrap_or_else(|_| {
        tracing::error!("op_dom panicked; returning null");
        "null".to_string()
    })
}
```

JS 侧这样用（来自 bootstrap.js）：
```js
Deno.core.ops.op_dom('query_selector', '', 'div.title');   // 返回 nodeId
Deno.core.ops.op_dom('set_attribute', nid, 'id\0main');     // arg2 用 \0 分隔 name/value
Deno.core.ops.op_dom('insert_before', newNid, refNid);
```

`op_dom_inner`（`ops.rs:132`）是一个大 `match cmd`，覆盖了几十个命令：
- 读：`document_node_id`、`query_selector`/`query_selector_all`、`get_attribute`、`text_content`、`inner_html`/`outer_html`、`parent_node`/`first_child`/`next_sibling`…
- 写：`set_attribute`、`append_child`、`remove_child`、`insert_before`、`create_element`…

**关键设计点：**

1. **anti-panic 边界（catch_unwind）** —— `ops.rs:117` 注释说明：DOM op 里的 panic 如果向上 unwind，会穿过 deno_core 进入 V8 的 FFI 帧，触发 `V8_Fatal → abort(3)`，**整个引擎和所有 CDP 客户端一起挂掉**。所以用 `catch_unwind` 把单次调用的 panic 降级成返回 `"null"`。这就是为什么 `Cargo.toml` 里 `panic = "unwind"` 不能改成 `abort`。

2. **节点用整数 ID（`NodeId(u32)`）跨界传递**，而不是传对象指针。DOM 树是 Rust 侧的 arena（`obscura-dom/src/tree.rs`），JS 只持有数字 id。返回值统一序列化成字符串（`"-1"` 表示空，`"null"` 表示失败）。

3. **防御性解析** —— 看 `append_child`（`ops.rs:282`）：如果 arg 解析失败（比如 JS 传了 `"undefined"`），默认会变成 `0`（document 根节点），静默操作根节点会破坏整棵树。所以这里要求两个参数都必须是合法正整数，否则返回 `false`。

4. **id 索引一致性** —— `set_attribute` 改 `id` 时（`ops.rs:264`）会同步更新 `id_index`；而 `get_element_by_id`（`ops.rs:170`）因为索引是 best-effort（不随 reparent 更新），会先查索引再校验节点是否仍在活动文档里，不行就退化成全树扫描。

## 1.3 异步副作用：`op_fetch_url`

脚本里的 `fetch()` / `XHR` 最终落到 `op_fetch_url`（`ops.rs:587`，`#[op2(async)]`）。它把网络 I/O 真正交给 Rust：

执行顺序（重要，体现了多层安全/拦截）：
1. **SSRF 校验** `validate_fetch_url`（`ops.rs:601`）—— 默认拦截内网/loopback。
2. **用户黑名单** —— 遍历 `gs.blocked_urls`，命中 `*` / 子串 / glob 就返回 `blocked`（`ops.rs:617`）。
3. **记录资产** —— `gs.fetched_urls.push(url)`，供 `--dump assets` 列出页面引用的子资源（issue #301）。
4. **代理透传** —— 取 `BrowserContext` 的 `proxy_url`，让 JS 发起的 fetch 也走代理（issue #139，否则会静默绕过代理）。
5. **请求拦截** —— 如果开了拦截，构造 `InterceptedRequest` 发到 channel，`await resolve_rx` 等客户端裁决（Fulfill/Fail/Continue）。这就是 CDP `Fetch` domain 拦截 JS 请求的底层机制。

## 1.4 加一个 Web API 的标准流程

1. 在 `bootstrap.js` 写 JS shim，暴露 API 表面；
2. 在 `ops.rs` 写 Rust op 执行副作用；
3. 在 `build_extension()` 注册该 op。

参考 `docs/Adding-a-CDP-method-or-Web-API.md`。

## 1.5 启动快照加速

`runtime.rs:15` 用 `include_bytes!(env!("OBSCURA_SNAPSHOT_PATH"))` 加载预编译的 V8 快照。`build.rs` 在编译期把 7300 行的 bootstrap.js 预先执行成快照，**运行时无需重新解析/编译 bootstrap**，这是启动「instant」的关键。

---

# ② CDP 并发模型（最精彩的工程部分）

核心约束：**V8 的一个 isolate 同一时刻只能被一个 OS 线程进入**，而 Obscura 把「一个 Page 一个 JsRuntime」全部跑在**单个 OS 线程**的 `tokio::task::LocalSet` 上（因为 `JsRuntime` 是 `!Send`）。两个页面的 V8 future 一旦在 `.await` 处交错，就会触发 V8 的 `heap->isolate() == Isolate::TryGetCurrent()` 断言，`V8_Fatal → abort(3)`，**没有 Rust panic，直接进程级崩溃**。

这一节讲 Obscura 如何在「单线程 + 单 isolate」的硬约束下做到「多客户端并发」。

## 2.1 全局 V8 锁（issue #19 的 "Option 1"）

`crates/obscura-js/src/v8_lock.rs`（仅 27 行，但是整个并发模型的地基）：

```rust
static V8_LOCK: OnceLock<Mutex<()>> = OnceLock::new();
pub fn global() -> &'static Mutex<()> { V8_LOCK.get_or_init(|| Mutex::new(())) }
```

任何执行 `execute_script` / `run_event_loop` 的代码块，必须先拿这把 `tokio::sync::Mutex`，保证该块在线程上**连续执行**——前一个 isolate 完全退出，下一个页面才被允许进入。**它把「崩溃」转化成了「延迟」**。

文件头注释明确写了：真正并发的方案是给每个 JsRuntime 绑定独立 OS 线程（"Option 2"），是更大的重构，单独 tracking。

## 2.2 dispatcher 里的锁优化

`crates/obscura-cdp/src/dispatch.rs:286`：

```rust
let _v8_guard = if is_v8_free_method(&req.method) {
    None                                            // 不碰 V8 的方法直接跳过锁
} else {
    Some(obscura_js::v8_lock::global().lock().await)
};
```

`Page.enable`、`Runtime.enable`、`Page.getFrameTree`、`Page.addScriptToEvaluateOnNewDocument`、`Page.createIsolatedWorld` 等**经审计确认不触碰 V8** 的方法绕过锁——这样 Puppeteer `newPage()` 的约 8 个建立连接的调用，不会排在某个兄弟页面的 V8 工作后面，建链与导航可以并行推进。注意 `get_session_page_mut`（会触发 suspend/resume_js）**不在**白名单里。

随后按 `domain` 路由到各 handler（`dispatch.rs:325` 的大 match：Target/Page/DOM/Runtime/Network/Fetch/Input/Storage/LP/Accessibility…），`Emulation`/`Log`/`Audits` 等接受但 no-op（否则 Puppeteer 连接阶段就会断）。

## 2.3 每命令看门狗（cdp_watchdog）

锁保证「连续」，但不保证「有界」。一个失控的 `Runtime.evaluate` 或同步 DOM op 会一直占着全局锁，把所有 session 永久卡死。长时间运行的 server 不能像一次性 CLI 那样直接退进程，只能**终止那个闯祸的 isolate**。

`crates/obscura-js/src/cdp_watchdog.rs`：一个**共享的单看门狗线程**，而非每命令 spawn/join 一个线程（每命令省 ~240µs 热路径开销）。

- `arm(handle, budget)`（`cdp_watchdog.rs:88`）—— O(1)，往一个 slot 写入 deadline + isolate handle + 单调 `gen` 计数，notify 看门狗线程。
- 看门狗线程 `watchdog_loop`（`cdp_watchdog.rs:50`）—— 用 `Condvar::wait_timeout` 等到 deadline；超时则 `slot.fired = true; handle.terminate_execution()`。
- `disarm(armed)`（`cdp_watchdog.rs:107`）—— 返回是否已 fire；只在 slot 仍是自己的（`gen` 匹配）时才清。

dispatcher 的配合（`dispatch.rs:305` 和 `:353`）：
```rust
let cmd_watchdog = ... arm(h, cmd_budget_ms);   // 默认 60s，OBSCURA_CDP_COMMAND_TIMEOUT_MS 可调，0 关闭
// ...执行 handler...
if let Some(wd) = cmd_watchdog {
    if obscura_js::cdp_watchdog::disarm(wd) {     // 已 fire
        page.cancel_v8_termination();             // 必须清掉 V8 的 terminating 标志，否则下条命令也被误杀
    }
}
```

**正确性依赖于 V8 锁的串行化**：arm 与 disarm 之间调用方持有 V8 锁，所以不会有第二条命令来 arm，单 slot 专属于当前命令（见 `cdp_watchdog.rs:9` 注释）。

## 2.4 server 的两层线程结构

`crates/obscura-cdp/src/server.rs`：

- **独立 accept 线程做阻塞 I/O**（`server.rs:155`），永远不和 LocalSet 的 V8 工作争用；接受到的连接通过**有界 channel** 转交给 LocalSet。
- 如果有界 channel 满了（LocalSet 饱和），accept 线程**直接干净地关闭新连接**而不是排队（`server.rs:275`），这是一种背压（backpressure）。
- 主体 CDP 处理在 `tokio::task::LocalSet` 上的 `cdp_processor`（`server.rs:182`）。

## 2.5 长任务 spawn 出去保持并发（导航拦截路径）

`process_with_interception`（`server.rs:482`）是为了让**导航/eval 这种长任务不阻塞 dispatcher 继续处理其它 CDP 消息**：

1. 从 `ctx.pages` 里把目标 page **取出来**（`remove`，`server.rs:517`）。
2. **suspend 其它所有页面的 JS**（`server.rs:533`）——因为接下来要 spawn 的导航任务会构造新 isolate，而 V8 不允许同线程存在两个 entered isolate。
3. `spawn_local` 一个导航任务（`server.rs:557`），任务内部**先拿 v8_lock** 再 `navigate_with_wait`。
4. 父任务进入一个 `select!` 循环（`server.rs:600`），但**不能**把外来 CDP 消息直接路由给 handler（那些 handler 会 suspend 其它页面、drop JsRuntime，触发 V8 断言）。所以外来消息被**塞进 `deferred` 队列**，等导航彻底完成、其 JsRuntime 不再在 LocalSet 上飞了，外层循环再处理。

`server.rs:591` 有一段关键注释：`v8_lock` 是 `tokio::sync::Mutex`，**在 V8 op 内部的 `.await`（如 `op_fetch_url` 的 `resolve_rx.await`）处会被释放**，所以它并不能保证 V8 enter/exit 在线程上严格连续——这就是为什么除了锁，还需要 suspend_js + deferred 队列这套额外机制。这些都是 issue #19 及其后续 PR #36 反复踩坑后的产物。

## 2.6 session 模型

`sessionId` 形如 `"{targetId}-session"`；dispatcher 用入帧里的 `sessionId` 在 `ctx.sessions`（`dispatch.rs:14`）里查到 `page_id` 再定位 `Page`。`CdpContext`（`dispatch.rs:12`）还维护 isolated worlds、`valid_context_ids`、`next_isolated_context_id`（issue #51/#192：context id 必须像真 Chrome 那样递增且不复用，否则 Playwright 的 locator 会挂）。

---

# ③ 反检测 stealth

`--stealth` / `--features stealth` 做两件事：**网络层换 client（TLS 指纹）** + **JS 层注入指纹 shim**。

## 3.1 网络层：`wreq_client.rs`（TLS / JA3 指纹）

`crates/obscura-net/src/wreq_client.rs`（整体 `#[cfg(feature = "stealth")]`）。

普通模式用 `reqwest`，stealth 模式换成基于 `wreq` 的 `StealthHttpClient`，关键在 `with_proxy`（`wreq_client.rs:38`）：

```rust
let emulation_opts = wreq_util::Emulation::builder()
    .profile(wreq_util::Profile::Chrome145)      // 模拟 Chrome 145
    .platform(wreq_util::Platform::Linux)
    .build();
let builder = wreq::Client::builder()
    .emulation(emulation_opts)                   // 随机化/对齐 TLS ClientHello、密码套件顺序、HTTP/2 设置
    .timeout(Duration::from_secs(30))
    .redirect(wreq::redirect::Policy::none());   // 自己手动跟重定向（见下）
```

要点：
- **TLS ClientHello / 密码套件顺序 / 扩展顺序**被对齐到真实 Chrome 145，规避 JA3/JA4 指纹检测。普通 reqwest 的 ClientHello 一眼就能被识别成「非浏览器」。
- UA 固定为 `STEALTH_USER_AGENT`（`wreq_client.rs:21`，Chrome 145 / Linux x86_64）。
- **重定向自己手动跟**（`wreq_client.rs:83`，最多 20 跳），因为每跳都要：先查 `is_blocked` 拦截器、注入 cookie header、收集 `set-cookie` 进自己的 `CookieJar`。
- `in_flight` 原子计数器供 `is_network_idle()` 判断 `networkidle0/2`。

## 3.2 追踪器拦截：`blocklist.rs`

`crates/obscura-net/src/blocklist.rs` + `pgl_domains.txt`（3500+ 域名，编译期 `include_str!` 内联）。

`is_blocked(host)`（`blocklist.rs:24`）的匹配逻辑：先精确匹配，再**逐级剥掉子域**向上匹配父域：

```rust
let mut domain = host;
while let Some(pos) = domain.find('.') {
    domain = &domain[pos + 1..];         // www.google-analytics.com → google-analytics.com → ...
    if bl.contains(domain) { return true; }
}
```

所以 `ssl.google-analytics.com` 也会被拦。请求出站前（`wreq_client.rs:69`）命中就直接返回一个 `status: 0` 的空响应，**追踪器脚本根本不会加载**。

## 3.3 JS 层指纹 shim：bootstrap.js

stealth 通过全局开关 `globalThis.__obscura_stealth` 控制（`bootstrap.js:17` 起，且该变量名本身被藏起来，`Object.keys(window)` 看不到）。覆盖面：

- **`navigator.webdriver`**（`bootstrap.js:2821`）—— 把 `webdriver` 从实例移到一个瘦原型上，让 `Object.getOwnPropertyDescriptor(navigator, 'webdriver')` 返回 `undefined`，与真实 Chrome 一致。
- **native function masking**（`bootstrap.js:76`）—— `Function.prototype.toString` 对内部函数返回 `function name() { [native code] }`，并用 `_markNative()` 标记所有 shim 方法（如 `bootstrap.js:5757`），避免「toString 暴露 JS 实现」这一经典检测。
- **`event.isTrusted`**（`bootstrap.js:4106`）—— `new Event()` 默认 `isTrusted === false`（issue #303），而 Obscura 派发的合成事件可通过 `__obscura_markTrusted` 标为 `true`。
- **canvas 指纹**（`bootstrap.js:5480` 起的 `_Canvas2D`，`toDataURL` 在 `bootstrap.js:5744`）—— 真画了内容就编码 PNG，否则返回稳定的 `_fp('canvasFingerprint')`，做到 per-session 一致但跨 session 随机。
- **WebGL 指纹**（`bootstrap.js:5695`）—— 伪造 `getParameter`：`UNMASKED_VENDOR_WEBGL`/`UNMASKED_RENDERER_WEBGL` 返回 `_fp('gpuVendor')`/`_fp('gpu')`，并提供完整的 WebGL 常量/方法表，让特征探测脚本拿到自洽的值。
- **`navigator.userAgentData`**（`bootstrap.js:2737`、`:6830`）—— 提供 Chrome 145 的高熵 brands 与 `getHighEntropyValues`。
- **hardwareConcurrency / deviceMemory**（`bootstrap.js:6814`）—— 从一组合理值里按 per-session 随机种子选（stealth 下范围更「像真机」，如 `[4,6,8,12,16]`）。

核心思想：**所有指纹值由一个 per-session 种子（`_fp`/`_fpRand`）派生**——同一会话内自洽稳定（多次读取一致），不同会话间随机（避免所有实例长一个样）。这正是指纹检测脚本会去校验的两个维度。

---

# ④ 导航主流程

入口 `Page::navigate_with_wait_post`（`crates/obscura-browser/src/page.rs:766`），是 `fetch` CLI、CDP `Page.navigate`、`scrape` 共同的导航实现。

## 4.1 硬超时包裹

`page.rs:787`：整个导航被 `tokio::time::timeout` 包住，默认 30s（`OBSCURA_NAV_TIMEOUT_MS`）。注释解释动机：dispatcher 在整个 handler 期间持有 V8 锁，若一次导航（慢首包 + JS 重定向链 + settle）拖 60+ 秒，会卡死所有其它 in-flight CDP 请求。超时则把生命周期标记为 `Failed` 并返回错误。成功才 `push_history`。

## 4.2 重定向/JS 导航链循环

真正干活的是 `navigate_with_wait_post_inner`（`page.rs:851`），核心是一个最多 10 跳的循环（`REDIRECT_LIMIT`，`page.rs:861`）：

```rust
for chain in 0..REDIRECT_LIMIT {
    self.navigate_single(&current_url, wait_until, &current_method, &current_body).await?;
    if let Some((next_url, next_method, next_body)) = self.take_pending_navigation() {
        if cross_scheme_to_file(&current_url, &next_url) {
            // SOP 闸门：禁止 http(s) 页面把自己导航到 file:// 再读取本地文件内容
            break;
        }
        current_url = next_url; current_method = next_method; current_body = next_body;
        // 继续下一跳
    } else {
        break;  // 没有待处理导航，结束
    }
}
```

`navigate_single` 做单页的：抓取 → 解析 HTML 进 DOM → 跑内联脚本。脚本里如果设置了 `location.href = ...` 或提交了表单，会通过 `op_navigate`（`ops.rs:1047`）把「待处理导航」记到 state 里，循环外层用 `take_pending_navigation()`（`page.rs:1502`）取出来继续，从而支持 **JS 触发的客户端跳转链**与 **302 表单提交跳转**（README 里登录例子就靠这个）。

**安全闸门 `cross_scheme_to_file`**（`page.rs:77`）：阻止「非 file 页面」JS 导航到 `file://`——否则一个 http 页面可以 `location.href='file:...'` 然后在 onload 里读取本地文件的 `document.body`，构成 SOP 越权。子资源策略 `subresource_allowed`（`page.rs:95`）：http(s)/data 总允许，file 仅当页面本身来自 file。

## 4.3 settle：让异步工作落定

`settle`（`page.rs:814`）在导航后**泵 JS 事件循环**，让 `setTimeout`/`setInterval`、microtask、in-flight `fetch`、testharness 的完成回调等异步工作跑完：

```rust
if let Some(js) = &mut self.js {
    let _ = js.run_event_loop_bounded(max_ms).await;
}
```

注意它走的是 **watchdog 守护的 `run_event_loop_bounded`**，而不是普通 `tokio::time::timeout`——因为一个 SPA 可能用同步 microtask 风暴把线程钉死在 V8 里，普通 timeout 无法抢占（这与 ① / ② 节的 watchdog 是同一套机制）。没有 settle，页面会被定格在 load 事件那一刻，所有 timer 驱动的内容都会丢失。

## 4.4 生命周期与 waitUntil

`crates/obscura-browser/src/lifecycle.rs` 定义状态机：

```
init → commit → domcontentloaded → load → networkidle2 → networkidle0
```

`waitUntil` 阻塞到对应级别才返回；CDP 侧把每次状态跃迁 emit 成 `Page.lifecycleEvent`，Puppeteer/Playwright 的 `goto` 在客户端等到匹配事件后 resolve。`networkidle0/2` 的判断来自 net client 的 `in_flight` 活跃请求计数（见 ③ 与 `client.rs:585 is_network_idle`）。

## 4.5 完整一跳的内部调用

```
navigate_single
  ├─ obscura-net   client.fetch / fetch_with_method  (HTTP，含重定向/cookie)
  ├─ obscura-dom   parse_html → tree_sink → DomTree   (html5ever 流式建树)
  └─ obscura-js    init_js + execute 内联 <script>     (拿 v8_lock，watchdog 守护)
        └─ 脚本里的 fetch()/XHR → op_fetch_url（异步，见 ①）
        └─ 脚本里的 location.href= → op_navigate → pending_navigation
```

---

## 串起来看：这四块如何协同

- **导航主流程（④）** 是骨架，它在 `navigate_single` 里调用 **JS 桥（①）** 跑脚本、改 DOM；
- 跑脚本时必须持有 **V8 锁（②）**，并被 **watchdog（②）** 守护防止卡死；
- 脚本发起的网络请求经 **op_fetch_url（①）** 落到 **net 层**，stealth 下走 **wreq + blocklist（③）**；
- 整个过程对外暴露为 CDP，由 **dispatcher + server 的并发模型（②）** 在单线程单 isolate 的约束下伪装成「多页面并发」。

四块的共同主题是同一个根本约束反复出现：**V8 单线程单 isolate + 不可被 tokio 抢占的同步执行**。锁解决「不能交错」，watchdog 解决「不能无界」，suspend_js + deferred 队列解决「锁也挡不住的 await 内部交错」，catch_unwind 解决「panic 不能穿透 FFI」。读懂这条主线，就读懂了 Obscura 的工程精华。

---

*本文基于源码通读整理，行号对应当前 main 分支快照，重构后可能漂移，请以源码为准。*
