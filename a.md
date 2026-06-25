deno_core 的 op 机制通信: V8 里跑的 JavaScript,怎么调用你用 Rust 写的原生函数
use deno_core::op2;

#[op2(fast)]
fn op_add(a: i32, b: i32) -> i32 {
a + b
}

// 注册到 extension 里
deno_core::extension!(
my_ext,
ops = [op_add],
);


JS 那边就能调它(Deno 内部通过 Deno.core.ops 暴露):
const result = Deno.core.ops.op_add(1, 2);
console.log(result); // 3

deno_core 的 op 状态里借出来DOM树

obscura-net   ──► 抓回 HTML 字节流
                        │
obscura-dom   ──► parse_html(body)  ★ 这里构建 DOM 树（html5ever + tree_sink）
                        │ DomTree
obscura-browser ─► page.rs: self.dom = Some(dom)
                        │ rt.set_dom(dom)   ← 把建好的树交给 runtime
                        ▼
obscura-js    ──► runtime.rs: 收下树放进 ObscuraState，然后运行 JS
                        │ 运行页面脚本时，JS 经 op_dom 可进一步「修改」这棵树
                        ▼  （createElement/appendChild 等）
                    但「初始构建」不是它干的


ObscuraJsRuntime 是对 deno_core JsRuntime（即 V8）的封装，它干的是这几类事：
1.  构造 V8 
2.  注入状态: set_dom(:156) / set_url / set_cookie_jar / set_http_client ，把外部建好的东西塞进共享 ObscuraState
3.  初始化页面
4. 执行 JS  evaluate / evaluate_for_cdp(:271) / call_function_on，跑页面脚本、跑 CDP 的 Runtime.evaluate
5. 加载模块  load_module / load_inline_module （静态 import ... from 代码执行前,提前全加载；动态 import()运行到那一行才加载）
6. 对象管理: CDP RemoteObject 句柄管理
7.  健壮性： spawn_watchdog(:52) / 看门狗 ，超时强杀失控 isolate 


server.rs 是 CDP 的 WebSocket 接入层 + 并发调度，是在单线程单 isolate 约束下伪装多客户端并发

两层线程结构：
    1. 独立 accept 线程（阻塞 I/O）：排空内核 backlog、HTTP 控制面就地响应、WS 经有界 channel 转交
    2. tokio LocalSet（单线程）：跑主循环 + 各连接读写任务 + 导航任务

cdp_processor：单任务串行主循环 + deferred 队列排空时机
process_with_interception: 
    1. 先把 CDP 请求转成内部 PageCommand
    2. spawn onto LocalSet，返回一个 oneshot::Receiver
    3. 等待 oneshot::Receiver 完成，返回结果给客户端


page.rs: CDP Page 域的处理器——Puppeteer/Playwright 发来的 Page.* 命令最终都到这里
    1. 处理 Page.navigate / Page.reload / Page.setLifecycleEventsEnabled 等命令
    2. 处理 DOM 事件流：Page.frameNavigated / Page.lifecycleEvent / Page.domContentEventFired / Page.loadEventFired
    3. 处理 JS 执行结果：Runtime.consoleAPICalled / Runtime.exceptionThrown

dispatch.rs: CDP 方法路由器，负责把 WebSocket 收到的 JSON-RPC 消息分发到对应的域处理器
     1. 解包 Target.sendMessageToTarget（老式 Puppeteer/headless_chrome 的封装）；
     2. 获取全局 V8 锁（除非该方法经审计确认不碰 V8，见 is_v8_free_method）——这是
        单 isolate 并发模型的关键：保证每个 handler 在线程上连续执行，避免 V8 fatal abort；
     3. 装一个 per-command 看门狗（cdp_watchdog），防止某条命令占着 V8 锁卡死所有 session；
     4. 按 "Domain.method" 路由到 domains/ 下对应的处理器（Page/Runtime/DOM/...）；
     5. 把结果包成 CdpResponse，并排空 binding 调用队列生成 Runtime.bindingCalled 事件。

处理器（Page/Runtime/DOM/...）：

┌───────────────┬──────────────────────────────────────────────────────────┐
│    domain     │                          管什么                          │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Target        │ 创建/关闭页面（target）、attach 会话、浏览器上下文       │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Browser       │ 浏览器版本信息、关闭                                     │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Page          │ 导航、框架树、生命周期、preload 脚本                     │
├───────────────┼──────────────────────────────────────────────────────────┤
│ DOM           │ getDocument、querySelector、getOuterHTML、节点操作       │
├───────────────┼──────────────────────────────────────────────────────────┤
│ DOMSnapshot   │ 整页 DOM 快照                                            │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Runtime       │ evaluate、callFunctionOn、addBinding（执行 JS）          │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Network       │ enable、setCookies、setExtraHTTPHeaders、getResponseBody │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Fetch         │ 请求拦截（continueRequest/fulfillRequest/failRequest）   │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Input         │ 鼠标/键盘事件                                            │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Storage       │ cookie 存取                                              │
├───────────────┼──────────────────────────────────────────────────────────┤
│ LP            │ getMarkdown（DOM→Markdown，Obscura 自定义域）            │
├───────────────┼──────────────────────────────────────────────────────────┤
│ Accessibility │ 无障碍树                                                 │
└───────────────┴──────────────────────────────────────────────────────────┘
Browser 最简单：返回固定的版本信息之类，既不碰页面状态也不针对某个会话，所以只要 method 和 params。
Target 要 ctx（它要新建/删除页面、改 sessions 表），但不传 session_id —— 因为 Target 命令是「浏览器级」的，它自己从 params 里取 targetId，而不是靠当前会话定位某个已有页面。
其余大多数都要 session_id —— 因为它们要操作「当前这个页面」（导航、求值、查 DOM…），得先靠 sessionId 找到目标 Page。




WebSocket 帧
    │ server.rs       ← 接入 + 并发调度
    ▼ dispatch.rs     ← 路由 + V8 锁 + 看门狗
    ▼ domains/page.rs ← Page 域处理 + 事件流
    ▼ runtime.rs      ← V8 运行时
    ▼ ops.rs / bootstrap.js ← JS↔Rust 桥



1. 抓回来是空壳 / 缺数据（内容靠 JS 渲染）
    用 React/Vue 写的现代网站——新版 Reddit、Twitter/X、很多招聘网站的职位列表、SaaS 产品的公开看板。
2. 需要登录、点击、提交表单、滚动加载
3. 要等异步加载的内容
   电商商品页的价格/库存、新闻页的评论区、信息流的无限滚动——HTML 骨架先到，具体数据由 XHR 单独请求后填进去
4. 站点有基于 JS 的反爬检测（需要 stealth 伪装）
5. 要大规模并发爬取并维持 cookie 会话
   登录一次，把 cookie 持久化到目录（obscura 自己执行表单提交）

   要抓几千个页面，且内容需要登录才能看，或站点靠 cookie 做分页/反爬

   obscura ... --storage-dir ./session

   obscura scrape url1 url2 url3 ... url1000 \
   --concurrency 25 \
   --storage-dir ./session \
   --eval "document.querySelector('.member-only').textContent" \
   --format json

    obscura fetch https://site.com/login --storage-dir ./session --eval "
    document.querySelector('#user').value='me';
    document.querySelector('#pass').value='pw';
    document.querySelector('form').submit();
    "