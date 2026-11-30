## 前言

嗨，Swift 社区的小伙伴们 👋

这是 **Swift 编辑组自主整理的第一百一十三期周报**。经过一段时间的打磨，目前周报的各个模块已经逐步稳定下来，也越来越贴近大家的阅读习惯。

如果你对内容选题、结构安排或呈现方式有任何建议，**非常欢迎在文末留言**，你的反馈会直接影响后续周报的方向。

Swift 周报已在 GitHub 开源：
[https://github.com/SwiftCommunityRes/SwiftWeekly](https://github.com/SwiftCommunityRes/SwiftWeekly)

欢迎提交 issue、投稿或推荐内容。目前计划 **每两周发布**，也非常欢迎志同道合的朋友加入编辑组。

所有跌撞走过的路途都不会白费，曾经默默扛下的困顿皆炼化成底气，托着你坚定走向更开阔的远方。👊👊👊

> **本期精选速览**
>
> * **新闻和社区**：时隔约3年苹果Product(RED)系列重出江湖，AirPods腕带等有望下月登场
> * **提案**：任务取消范围、浮点运算符等 3 项审查中，另有 4 项通过、1 项被拒绝
> * **Swift 论坛**：BSDNetworking 纯 Swift Socket 封装、Skip 整合官方 Swift-Java 互操作、SE-0566 结果构建器泛型推断
> * **推荐博文**：Swift 变异测试工具 xcmutate、TextKit 2 笔记应用 Coffee、SwiftPM 11 月更新

## 话题讨论

苹果裁撤 Siri 旧架构团队、力保新一代 AI 研发，但一年一度的发布日历让重大更新的路线图早早定死。**面对 OpenAI、Meta、谷歌按周迭代的智能体，你觉得苹果的 AI 追赶是「已经追上」，还是「又慢半拍」？**

1. 已经追上：裁掉旧架构正是为了轻装上阵，2027 年的智能体 Siri 值得期待
2. 仍然慢半拍：一年一度的发布日历，注定打不过按周迭代的竞品
3. 输在起跑线：模型能力、第三方应用生态落后太多，光靠系统权限补不上
4. 慢但扎实：隐私口碑与系统级权限是别人难以复制的护城河，不必跟风求快

欢迎在留言区写下你的选择和理由，**下期周报将公布投票结果与读者观点摘要**。

**上期投票结果：**

![](https://files.mdnice.com/user/38782/04dbef0b-d51f-47e8-8c55-3a68b3ad820d.jpg)

上期「AI 利弊」投票中，50% 的读者认为 AI 利大于弊，27% 觉得利弊取决于能否快速掌握技能，20% 担心岗位被替代，仅 3% 认为不必焦虑——整体乐观，但普遍把它看作一场需要主动适应的变化。

## 新闻和社区

### iPhone 18 量产再度推迟

*2026 年 11 月 28 日｜来源：cnBeta*

据微博爆料者「定焦数码」称，iPhone 18 与 iPhone 18e 尚未进入大规模量产，量产启动时间已从此前预计的 10 月下旬推迟到 **2027 年元旦前后**。今年 10 月该消息源曾表示标准版生产目标定在 11 月下旬、苹果正准备建立较大库存，最新说法比此前两个目标都更晚。


![](https://files.mdnice.com/user/38782/c12512d4-859e-4d06-a8d8-6e65d7c03c25.png)


**配置预期**：两款机型均将搭载 A20 芯片，运行内存可能从 8GB 提升至 9GB，并采用苹果自研的 C2 调制解调器；此外还传出将配备更大容量电池，iPhone 18e 则可能迎来前置摄像头升级。

**发布节奏**：彭博社记者马克·古尔曼此前指出，两款设备预计明年 2 月或 3 月发布。若时间表不变，1 月才开始量产将让苹果积累库存的时间比往年更紧张。

### 时隔约 3 年苹果 Product(RED) 系列重出江湖，AirPods 腕带等有望下月登场

*2026 年 11 月 25 日｜来源：IT之家*

彭博社马克 · 古尔曼 11 月 24 日在 X 平台爆料，苹果有望重启与 Product(RED) 的长期合作，并在 12 月初 / 圣诞节假期集中推出一批红色特别版产品。


![](https://files.mdnice.com/user/38782/126bfef6-56ad-48e5-9c25-7bfabef3c149.png)


**新品阵容**：红色版 AirPods 腕带、Apple Watch 运动表带，与红色 HomePod mini 2、红色 AirPods Max 2 一同在 12 月初发布；另有消息称 12 月还会推出采用 Product(RED) 的 AirTag。


![](https://files.mdnice.com/user/38782/09ca786f-da65-4ef6-ad6c-2e47b6e0bc33.png)


**背景与契机**：Product(RED) 是以「消费即公益」为模式的公益品牌，由 Bono 与 Bobby Shriver 于 2006 年创立，苹果自同年参与，通常以「红色特别版」形式推出产品并说明捐赠安排。苹果最后一款 RED 配色 iPhone 是 2025 年停产的 iPhone SE 3，全产品线最后一款则是 2023 年 9 月的 Apple Watch Series 9，此后该系列空窗约 3 年。本次重启的重要契机是 12 月 1 日第 39 个世界艾滋病日（全球主题「Ending AIDS starts with access」，中国主题「健康优先，共建共享，终结艾滋」）。

### 苹果调整 Siri 旧架构团队 新一代 AI 研发持续推进

*2026 年 11 月 25 日｜来源：品玩*

科技记者 Mark Gurman 透露，苹果近期针对 Siri 团队的裁员主要波及负责旧有底层架构的员工，新一代 AI 系统研发团队未受影响。

**节奏争议**：苹果试图加快开发节奏、将重大更新分散至全年推送，但内部员工尚未感受到运营模式的显著变化。在软件工程高级副总裁 Craig Federighi 主导的 A 至 G 发布日历下，重大系统更新的路线图通常在前一年夏末或初秋即已确定，限制了应对竞品技术突破的灵活性；而其他 AI 厂商的模型与服务迭代频率远高于苹果一年一度的系统更新周期。

**进度与底牌**：Siri 目前仍有响应速度慢、第三方应用集成有限及听写体验下滑等短板。苹果正开发更先进的 AI 智能体，预计最早 2027 年底推出；Siri 多步骤控制苹果自有应用的功能预计 12 月上线，第三方应用支持安排在 2027 年。Gurman 认为，竞品智能体可能通过沉淀用户偏好形成高迁移成本，而苹果的隐私口碑与系统底层权限仍是其竞争筹码。

![](https://cdn.pingwest.com/portal/2026/11/25/images_(1).jpg?x-oss-process=style/article-body)

## 提案

### 通过的提案

[SE-0558](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0558-mutablespan-bulk-updates.md "SE-0558")
**MutableSpan 的批量更新操作和 MutableRawSpan** 提案已通过审查。

该提案此前已在 **第一百一十期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0560](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0560-swiftpm-build-configuration-conditional-target-dependencies.md "SE-0560")
**为目标依赖项构建配置条件** 提案已通过审查。

该提案此前已在 **第一百一十一期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0562](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0562-subscript-ownership-parameters.md "SE-0562")
**下标参数的所有权** 提案已通过审查。

该提案此前已在 **第一百一十二期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0564](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0564-split-continuations.md "SE-0564")
**拆分 Continuation** 提案已通过审查。

该提案此前已在 **第一百一十二期周报** 的「正在审查的提案」模块中做过详细介绍。

### 正在审查的提案

[SE-0567](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0567-relaxed-floating-point-operators.md "SE-0567")
**宽松的浮点运算符** 提案正在审查。

在浮点类型上定义运算符，允许编译器应用常规代数变换，使用户更容易明确地权衡位可重复性以提高性能。

[SE-0568](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0568-task-cancellation-scopes.md "SE-0568")
**任务取消范围** 提案正在审查。

介绍 `withTaskCancellationScope` 和 `TaskCancellationScope`。范围使任务的一部分可以自行取消，而无需取消整个任务。这允许库在不创建子任务的情况下取消操作，仅用于获取单独的取消边界。

[SE-0569](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0569-move-toplevelencoder-and-topleveldecoder-to-the-stdlib.md "SE-0569")
**将 TopLevelEncoder 和 TopLevelDecoder 移动到标准库** 提案正在审查。

将 `TopLevelEncoder` 和 `TopLevelDecoder` 协议从 Apple 专用的 Combine 框架移动到标准库（跨所有平台）。

### 拒绝的提案

[SE-0549](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0549-swiftpm-proxy-configuration.md "SE-0549")
**软件包管理器 HTTP 代理配置** 提案被拒绝。

该提案此前已在 **第一百零九期周报** 的「正在审查的提案」模块中做过详细介绍。

## Swift论坛

### 1、BSDNetworking：面向底层网络开发的 Swift 6 BSD Socket 封装

作者：ladin_sa ｜ 发布日期：2026-11-29
[阅读原帖](https://forums.swift.org/t/introducing-bsdnetworking-a-pure-swift-6-bsd-socket-wrapper-for-low-level-networking-because-network-framework-hides-too-much/91196 "Introducing BSDNetworking: A pure Swift 6 BSD Socket wrapper for low-level networking (because Network.framework hides too much)")

作者在 macOS 上开发自定义 DHCP/PXE 启动服务器时，发现 **Network.framework** 的抽象无法满足 UDP 广播、接收接口识别和指定出口接口等底层需求，因此创建了 **BSDNetworking**：一个用 **Swift 6** 编写、围绕 Darwin BSD sockets 的轻量封装。

该库直接暴露 `recvmsg`、`sendmsg` 和 `setsockopt`，处理 `cmsghdr` 控制消息的内存对齐，并支持 UDP 广播、通过 `IP_RECVIF` 获取入站接口索引，以及通过 `IP_PKTINFO` 读取目的地址或指定出站接口。帖子示例将套接字绑定到 `0.0.0.0:67`，接收 DHCP 广播后从控制消息中提取接口信息。作者称实现可通过 Swift 6 严格并发检查，但套接字封装使用的是 **@unchecked Sendable**，其线程安全仍需实现自行保证。

项目采用 AGPLv3 开源，作者正在征求 API 设计与控制消息指针处理方面的反馈。目前回复主要帮助修正仓库链接，尚无深入的技术评审。

**点评：** 对需要广播和接口级控制的网络基础设施工具，这类封装提供了更直接的操作入口；实际使用前仍应核实底层内存处理与并发访问约定。

### 2、可视化 Swift 开发工具应该解决哪些痛点？

作者：Ravindu Danthanarayana ｜ 发布日期：2026-11-29
[阅读原帖](https://forums.swift.org/t/exploring-an-idea-for-a-visual-swift-developer-tool-what-are-your-biggest-pain-points/91184 "Exploring an idea for a visual Swift developer tool. What are your biggest pain points?")

作者正在探索一款 **Swift** 可视化开发工具，希望减少开发者在日志、命令行和多个工具之间来回排查的成本，目前尚未确定实现方向。他提出四类候选功能：**SwiftPM** 依赖关系浏览、构建失败诊断、构建性能分析，以及展示任务执行、取消和 **actor** 行为的并发调试界面。

讨论中的具体诉求包括：为 Xcode 增加只读模式、改善代码提示与断点响应、补齐语言概念的文档查询，以及提供 API 建模工具。并发方面，有人希望直观显示嵌套闭包的**隔离域**，并用图形标记区分 `await` 前后的同步代码段，帮助识别 actor 重入时可能被破坏的不变量。

**点评：** 目前这是需求征集，而非工具发布。隔离域与潜在挂起点的展示，是值得进一步验证的具体切入点。

### 3、为 Never 添加字符串描述协议遵循的讨论

作者：Dmitriy Ignatyev ｜ 发布日期：2026-11-10
[阅读原帖](https://forums.swift.org/t/conform-never-to-customstringconvertible/90617 "Conform Never to CustomStringConvertible")

作者建议让 **Never** 遵循 **CustomStringConvertible** 和 **CustomDebugStringConvertible**，使含有不可达分支的泛型包装类型更容易满足条件遵循，减少项目自行添加追溯遵循的需要。由于 Never 没有实例，拟议实现可用空 `switch` 满足协议要求：

```swift
extension Never: CustomStringConvertible {
    public var description: String {
        switch self {}
    }
}
```

讨论焦点在于动机是否充分。Xiaodi Wu 指出，`CustomStringConvertible` 是字符串表示的定制点，不保证输出质量或稳定性，也不宜充当通用日志 API 的泛型准入条件；一般格式化可使用 `String(describing:)`，需要特定语义时则应定义自己的协议。讨论还强调，Never 的底类型语义并不意味着它应自动遵循所有协议。

**点评：** 这仍是提议阶段。除了考虑泛型组合的便利，也应先明确协议提供的语义保证。

### 4、Skip 探讨整合官方 Swift 与 Java 互操作基础设施

作者：Pierluigi Cifani ｜ 发布日期：2026-11-12
[阅读原帖](https://forums.swift.org/t/integrating-skip-apps-with-swift-java/90687 "Integrating Skip apps with swift-java")

**Skip** 维护者希望改用 **swift-java** 与 **swift-java-jni-core**，减少自有实现，让 Android 应用共享官方互操作基础设施。作者以约 19,000 个 JNI 入口的生产应用检验绑定生成，指出 `jextract` 对 `@MainActor`、闭包、协议和 `async` 等真实应用形态仍需完善，并建议提供可选的 Kotlin 输出层，支持可空类型、`suspend` 与 `Flow` 等惯用 API。

反向调用方面，建议让 `wrap-java` 读取 Kotlin 元数据，并补充共享运行时。JNI 层则需提供 ClassLoader、全局引用和异常处理等公共能力；作者报告，补齐这些能力后，Skip 桥接已能通过模拟器测试，性能与原实现相当。此外，他建议将 **swift-android-native** 纳入 swiftlang 组织，相关维护者表达了支持。

**点评：** 社区对 Kotlin 友好的接口和共享基础设施反应积极，但整合范围与推进方式仍在讨论中，尚不能视为迁移完成。

### 5、SE-0566：推断结果构建器属性的泛型参数

作者：Tony Allevato（评审负责人） ｜ 发布日期：2026-11-12
[阅读原帖](https://forums.swift.org/t/se-0566-infer-generic-arguments-of-result-builder-attributes/90702 "SE-0566: Infer generic arguments of result builder attributes")

**SE-0566** 由 Cal Stephens 提出，评审期为 2026 年 11 月 12 日至 26 日，目标是减少泛型**结果构建器**属性中的重复类型标注。例如，已有泛型 `ArrayBuilder<Element>` 时，可从声明的 `[String]` 结果类型推断 `Element`，省略显式的 `<String>`：

```swift
@ArrayBuilder
var arguments: [String] {
    "format"
    "--in-place"
}
```

评审中有人担心类型推断会恶化诊断。作者随后说明，更新后的算法根据声明或参数的返回类型，对选定的构建器方法进行类型检查，而不是留到转换后的构建器主体中才解析属性。对于仅支持数组的构建器，声明为 `Set<String>` 会报告无法推断泛型参数；数组中混入整数，则报告预期 String 的类型不匹配。

**点评：** 这项改进能降低自定义 DSL 的使用成本，诊断是否清晰也同样关键；所查评审帖尚未给出最终决议。

## 推荐博文

以下三篇文章非常值得一读，适合本周「提升技能 + 开阔思路」：

[我做了一个 Swift 变异测试工具，用来检查 AI 写的测试到底测了什么](https://forums.swift.org/t/i-built-a-mutation-testing-tool-for-swift-to-check-whether-ai-written-tests-actually-test-anything/91043 "我做了一个 Swift 变异测试工具，用来检查 AI 写的测试到底测了什么")

**摘要：** 这篇来自 Swift 论坛社区展示区的文章介绍了一款名为 xcmutate 的 Swift 变异测试工具。其出发点很具体：作者发现 AI 编码代理写的测试数量和覆盖率都在上涨，但大量断言过于宽松，逻辑写对写错都能通过——覆盖率只能说明某行代码被执行过，却无法说明它写错时会有测试失败。作者的做法是自动改写代码中的细微逻辑（如把 `>` 改成 `>=`），逐一跑测试并列出没有任何测试察觉的改动。与既有工具 Muter 相比，它主打差异驱动运行（`--since origin/main` 只变异 PR 涉及的代码）、把存活变异体以警告形式直接标在 Xcode 与 GitHub PR 的对应行上，并区分「未被测试触及」（NotReached）与「触及但无人察觉」（Survived）两类缺口。为避免误判，工具只在拿到证据时才给出结论，且提供 `xcmutate agent-guide` 与 JSON 报告，让编码代理据此补齐缺失的测试。

[Coffee：一款用 AppKit 与 TextKit 2 写成的 Mac Markdown 笔记应用](https://forums.swift.org/t/coffee-a-markdown-notes-app-for-mac-built-on-appkit-and-textkit-2-with-an-mcp-server-in-swift/91177 "Coffee：一款用 AppKit 与 TextKit 2 写成的 Mac Markdown 笔记应用")

**摘要：** 这篇论坛分享记录了作者独力开发数月的一款跨平台 Markdown 笔记应用的技术取舍。编辑器完全基于 AppKit 与 TextKit 2 而非 WebView，Markdown 原文原样存放在文本存储中，标题、隐藏标记、表格与折叠区块则通过 attributes 和自定义 layout fragments 呈现；作者用代价换来的教训是「永远不要碰 text view 的 layoutManager」，否则它会悄悄退回 TextKit 1。长文档则采用先渲染屏幕内内容、其余留给下一个 runloop 周期的策略，250 KB 的笔记也能瞬时打开。其中 Mermaid 流程图、时序图、甘特图与 ER 图全部用 Core Graphics 原生绘制并以 Swift 实现排版，且在无法绘制时会指出具体出错行。此外应用内置了用 Swift 手写的 MCP server，通过 stdio 上的换行分隔 JSON-RPC 让 Claude 等外部应用读写笔记，5000 篇笔记的搜索约 14 毫秒、常驻内存约 50 MB。

[What's New in SwiftPM - Nov 2026](https://forums.swift.org/t/whats-new-in-swiftpm-nov-2026/90908 "What's New in SwiftPM - Nov 2026")

**摘要：** 这篇来自 SwiftPM 维护团队的公告，趁着 release/6.5.x 分支刚刚从 main 切出，集中梳理了近期落地的特性，目前均可在 nightly snapshot 工具链中体验。提案层面包括：SE-0540 默认目标设置（便于在包内共享编译器与链接器设置）、SE-0536 包注册表搜索、SE-0535 全局镜像配置的编辑 CLI、SE-0547 基于本地 CAS 的编译缓存、SE-0545 构建性能调试选项、SE-0541 单个 target 内混用 Swift 与 C 家族源码，以及 SE-0501 生成可读的 HTML 覆盖率报告。此外还有多项工程改进：插件宿主工具现在也能使用预编译的 SwiftSyntax 二进制；模块别名机制经过重构，堵上了若干 soundness 漏洞；包注册表规范有了参考实现；SourceKit-LSP 在使用 6.5 工具链时默认改用 SwiftPM 自身的 BSP 实现来查询 target 与编译选项。

## 关于我们

**Swift 社区** 是由 Swift 爱好者共同维护的技术组织，主要通过微信公众号运营。

我们专注于 **Swift 实战、SwiftUI、Swift 基础** 三大方向，每周为你带来精选内容与最新生态资讯。

**关注公众号：「Swift社区」**
后台回复 “进群” 即可加入开发者交流圈。

<img width="500" alt="Swift社区" src="https://user-images.githubusercontent.com/24238160/132703149-34121c6c-fd18-491c-a697-58a0fabf3060.png">

特别感谢 Swift社区 编辑部的每一位编辑，感谢大家的辛苦付出，为 Swift社区 提供优质内容，为 Swift 语言的发展贡献自己的力量。
