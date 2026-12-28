## 前言

嗨，Swift 社区的小伙伴们 👋

这是 **Swift 编辑组自主整理的第一百一十五期周报**。经过一段时间的打磨，目前周报的各个模块已经逐步稳定下来，也越来越贴近大家的阅读习惯。

如果你对内容选题、结构安排或呈现方式有任何建议，**非常欢迎在文末留言**，你的反馈会直接影响后续周报的方向。

Swift 周报已在 GitHub 开源：
[https://github.com/SwiftCommunityRes/SwiftWeekly](https://github.com/SwiftCommunityRes/SwiftWeekly)

欢迎提交 issue、投稿或推荐内容。目前计划 **每两周发布**，也非常欢迎志同道合的朋友加入编辑组。

时光是温柔的执笔人，记载了这一路并肩前行的足迹；岁月是最耐心的匠人，会带着热忱镌刻独属于我们的印记！👊👊👊

> **本期精选速览**
>
> * **新闻和社区**：苹果CEO坐不住了？开出百万年薪抢人
> * **提案**：不可复制值动态转换等 3 项通过，C 数组现代化导入、作用域参数等 3 项审查中
> * **Swift 论坛**：错误追踪、become 保证尾调用、Scope parameters 生命周期表达
> * **推荐博文**：Swift社区动态：2026年12月版、官方 Swift SDK for MCP 达成 1.0、iOS 27 中的 TabRole.prominent

## 话题讨论

**近期短视频平台有一个热度很高的话题：「大专 + AI > 985」，一场 AI 与学历的碰撞，对此你怎么看？**

1. 能力至上：会用 AI 的大专生，能力绝对远超 985 高校生
2. AI 是放大器：会用工具和具备能力是两码事，越厉害的人越能放大 AI 的价值，它不是大专生的特权
3. 门槛没降：对求职而言，AI 只降低了入行门槛，没降低竞争门槛；高学历贬值不等于低学历升值

欢迎在留言区写下你的选择和理由，**下期周报将公布投票结果与读者观点摘要**。

## 新闻和社区

### 特努斯千万别急着把 Siri 做成超级 App

*2026 年 12 月 23 日｜来源：蓝鲸新闻*

Siri 要学会办事，就得苹果先放权。财联社消息称，苹果 Siri 团队正研发新一代 AI 智能体，相关岗位负责训练大模型理解请求、执行任务，并优化端侧运行效率。

**三条消息，一个信号**：OpenAI 推出可直接操作电脑的 macOS 应用 Skydive，官方称同模型下默认操作速度是 Claude Computer Use 的 17 倍；紧接前一天，12 月 14 日豆包手机助手下线了相关机型的系统级智能体服务——它最大卖点正是读屏、模拟点击、一句话跨 App 办事，最终却被头部 App 拦在门外。Skydive 展示了 AI 操作电脑的速度，豆包暴露了 Agent 落地绕不开应用生态的授权。对新任 CEO 特努斯而言，这是一道二选一：Siri 该替用户调用服务，还是把所有服务都吞进自己的界面？

**国产厂商已经先跑了一遍**：华为把小艺放在系统层负责拆解、协调任务，具体服务交给各模块；荣耀与阿里的分工则是阿里提供基础模型、荣耀负责系统、硬件与场景串联；小米「人车家」让任务在手机、车机、家居间接力；微信与多家厂商的 A2A 合作由手机助手提出请求、微信执行动作并以双重授权保护数据。这些样本说明，苹果只要守住任务编排、权限管理与用户体验，即便外部模型参与分工，也不会失去 AI 主动权——关键在于第三方 App 愿不愿意开门。

**Siri 越能干，苹果越难受**：若 Siri 成为统一入口，用户一句「帮我安排下周去上海的出差」即可查航班、订酒店、约车，这首先冲击的就是 App Store、搜索入口等苹果自身业务。开发者接入 Siri 后，产品界面与品牌也可能被绕开；若只要求开放能力却不回答订单归因与收益分配，再完善的接口也未必换来配合。iPhone Duo 折叠新机初期应用适配缓慢就是前车之鉴——看不到用户与收入回报，平台要求难以换取投入。苹果 AI 的谨慎，很大一部分源于商业模式上的自我保护。

**该放掉的是界面执念**：按特努斯最新表态，做出 AI 时代最好的个人计算设备比做出最好的模型更重要。因此 Siri 更适合做系统协调者，把请求交给 App 或平台自己的 Agent 完成，而非亲自包办每一步；授权需限定到动作与范围（如机票不超过 1500 元、支付前二次确认）、过程留痕、可随时暂停或接管。Skydive 的真正威胁是让操作系统退到后台，但系统不会因此失去作用——AI 越能直接操作电脑，越需要系统管理权限、确认关键动作并追溯责任。代理信用的建立比单纯提高点击速度更关键；未来 Watch、AirPods、汽车和家居设备都在感知与执行时，iPhone 未必是始终盯着的那块屏，却可以成为身份、记忆、支付与代理授权的汇聚点。

### 苹果 CEO 坐不住了？开出百万年薪抢人

*2026 年 12 月 23 日｜来源：智东西*

![](https://files.mdnice.com/user/38782/cfac207b-6dc7-407d-b123-18c59e1c9e90.png)

![](https://files.mdnice.com/user/38782/d3b4f201-cfd9-4c67-ad75-bd33978f2a7d.png)

**岗位与薪资**：12 月 19 日，苹果在官网挂出「Siri 智能体建模机器学习研究工程师」岗位，基本年薪 15.04 万~22.53 万美元（约合人民币 105 万~157 万元），定级 ICT3，位于加州库比蒂诺总部。这是全栈机器学习岗，横跨大模型后训练与端侧推理优化，要求顶尖软件工程能力及大语言模型训练经验，涵盖训练数据构建、训练微调、模型评测到系统架构设计。

![](https://files.mdnice.com/user/38782/2736d79e-5666-493a-a626-077e57a0bbfa.png)

![](https://files.mdnice.com/user/38782/ec85268e-4162-4209-b14c-3c8d753755dd.png)

**对比硅谷，出价保守**：智东西对比发现，OpenAI 同类岗位基本年薪 38 万~50 万美元（约 264 万~348 万元），最高报价是苹果的 2.22 倍；Anthropic 相关研究科学家岗位达 50 万~85 万美元（约 348 万~591 万元），是苹果的 3.77 倍。苹果的薪资沿用常规机器学习岗位档位，职级也仅为 ICT3——52 个在招 Siri 岗位中，29 个为 ICT4、9 个为 ICT5，此次岗位是仅有的 6 个 ICT3 之一。目前仍有 52 个 Siri 相关岗位在招，其中 50 个发布于今年 9 月之后；古尔曼 11 月 8 日爆料，特努斯曾因缺乏紧迫感向费德里吉施压，要求加快软件研发。

![](https://files.mdnice.com/user/38782/eb6dce54-e032-4f9c-a41a-77b6b3c3829c.png)

![](https://files.mdnice.com/user/38782/93dd51ed-6903-496b-b235-040060ab956c.png)

**端侧计划与对标**：苹果已于 11 月 3 日向开发者开放 Siri AI 接入测试，允许第三方 App 接入查快递、订座、下单等功能，明年春季可提交上架。古尔曼称苹果希望下一代 Siri 像 Meta Muse 一样持续跟踪用户目标、自主决定下一步；10 月 29 日一则 App Intelligence 招聘也透露，苹果正研发让用户通过 Siri 调用设备上每款 App 的端侧系统。结合此次岗位方向，外界将其解读为「端侧版 Muse」。

![](https://files.mdnice.com/user/38782/f81d83a6-547d-4cf6-8e9d-fefd387e4833.png)

**为何仍显保守**：a16z 合伙人奥利维亚·摩尔认为，核心在于 AI 尚未对苹果主营业务构成足够大的威胁——相比 AI 对谷歌搜索的冲击，iPhone 与 MacBook 受影响小得多，苹果因此缺乏押注 AI 的紧迫感。明年随着智能眼镜、机器人版 HomeView 等新品登场，Siri AI 还将承担串联多款硬件的重任。

![](https://files.mdnice.com/user/38782/00cd3fe2-0e65-477e-8a70-3d48e68401bf.png)

## 提案

### 通过的提案

[SE-0572](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0572-dynamic-casting-of-noncopyable-values.md "SE-0572")
**不可复制值的动态转换** 提案已通过审查。

该提案此前已在 **第一百一十四期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0568](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0568-task-cancellation-scopes.md "SE-0568")
**任务取消范围** 提案已通过审查。

该提案此前已在 **第一百一十三期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0567](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0567-relaxed-floating-point-operators.md "SE-0567")
**宽松的浮点运算符** 提案已通过审查。

该提案此前已在 **第一百一十三期周报** 的「正在审查的提案」模块中做过详细介绍。

### 正在审查的提案

[SE-0573](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0573-import-inline-arrays.md "SE-0573")
**现代化导入的 C 数组** 提案正在审查。

当目标平台支持时，使用固定长度 C 数组的 C、C++ 和 Objective-C API 现在可以使用 `InlineArray` 类型导入。

[SE-0574](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0574-sync-cancellation-escalation-handlers.md "SE-0574")
**同步 withTaskCancellationHandler 和 withTaskPriorityEscalationHandler** 提案正在审查。

引入 `withTaskCancellationHandler` 和 `withTaskPriorityEscalationHandler` 函数的同步过载，用于同步代码，但可能在 Swift Concurrency 任务上下文中执行。

[SE-0575](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0575-oneway-methods.md "SE-0575")
**nowait 和 @oneway 方法调用** 提案正在审查。

本提案引入了单向方法调用，用 `nowait` 关键字拼写，使其更容易与同步上下文中的隔离代码交互。它还引入了分布式方法的 `@oneway` 属性，该属性声明分布式方法可以使用 `nowait` 调用，以便此类调用可以利用底层的 fire-and-forget 传输机制。单向调用提供了一种有意的、安全且更高效的方式，可以在孤立的上下文中按顺序从任何上下文中排队异步工作。

## Swift论坛

### 1、错误追踪：定位错误的抛出位置与传播路径

作者：Ravindu Danthanarayana ｜ 发布日期：2026-12-25
[阅读原帖](https://forums.swift.org/t/pitch-error-traces-where-was-this-error-thrown-and-how-did-it-get-here/91990 "[Pitch] Error traces: where was this error thrown, and how did it get here?")

**核心内容与动机：** 错误到达顶层时，相关调用栈往往已经退出；若中途转换了错误，原始上下文也可能丢失。作者建议由编译器记录 **throw** 与错误经过的 **try**，帮助开发者仅凭 CI 或服务端日志还原传播路径。

**主要设计：** 在任务关联的缓冲区中保存返回地址，跨 **await** 保留追踪信息，不改变错误值；`catch` 抛出新错误时延续记录，正常处理或 `try?` 丢弃错误时清除记录。错误经过 **Result** 或 continuation 后再次抛出时，追踪会重新开始。文中的读取接口仅为示意，目前没有正式实现。

**讨论亮点：** Jonathan Grynspan 指出性能与二进制体积成本，并提到改善类型化错误测试追踪的 ABI 方向。作者随后放弃调试构建默认开启的设想，改为类似 sanitizer 的显式启用模式；混合插桩构建的正确性仍待解决。

**简要点评：** 对偶发故障排查很有价值，但需要先验证开销与追踪可靠性，不能把早期实验视为成熟方案。

### 2、使用 become 保证尾调用

作者：Pavel Yaskevich ｜ 发布日期：2026-12-15
[阅读原帖](https://forums.swift.org/t/pitch-guaranteed-tail-calls-with-become/91738 "[Pitch] Guaranteed tail calls with become")

**核心内容与动机：** 提议引入 **become** 语句，为解释器等场景提供有保证的尾调用，避免长期链式调用持续增长调用栈。实现仍在进行中。

**主要设计：** 以 `become f(...)` 表达将控制权交给另一个函数，并施加比普通 **return** 更严格的调用约束。草案涉及专用的 `@convention(calling: tail)` 调用约定；若目标平台无法保证尾调用，当前设计会报错，而非静默退化为普通调用。

**讨论亮点：** 社区关注不支持尾调用扩展的 WebAssembly 如何处理，以及 **become** 与 **return** 可能选择不同重载带来的意外行为。Michel Fortin 与 Joe Groff 还讨论了允许平台受限时退化为普通调用、但保留额外语义约束的"软保证"变体，这仍是讨论方向。

**简要点评：** 显式保证能帮助解释器与状态机开发，但跨平台行为和重载规则必须足够清晰，才能让性能承诺易于依赖。

### 3、将 Disconnected 的替换方法统一命名为 replace(with:)

作者：John McCall ｜ 发布日期：2026-12-16
[阅读原帖](https://forums.swift.org/t/pitch-rename-disconnected-exchange-newvalue-to-replace-with/91748 "[Pitch] Rename Disconnected.exchange(newValue:) to replace(with:)")

**核心内容与动机：** 提议将 **Disconnected** 的 `exchange(newValue:)` 改名为 **replace(with:)**，与 **MutableCell** 中"写入新值并返回旧值"的同类操作保持一致，减少 API 命名差异。

**主要修改：** 仅调整方法名及参数标签，保留替换语义、`@discardableResult` 和 **sending** 隔离区域要求。拟议签名如下：

```swift
@discardableResult
public mutating func replace(
    with newValue: consuming sending Value
) -> sending Value
```

**讨论亮点：** 该建议来自 Cell 的评审。作者强调 **Atomic.exchange** 应保持原名，因为 exchange 是原子操作领域的惯用术语；不需要旧值时，原子 API 通常应使用 `store`。Disconnected 当时尚未发布，仍有调整命名的机会，帖子暂无后续回复。

**简要点评：** 这是范围明确的一致性改进，既改善调用处的可读性，也保留了原子 API 的领域惯例。

### 4、通过作用域参数表达类型与函数的生命周期关系

作者：John McCall ｜ 发布日期：2026-12-18
[阅读原帖](https://forums.swift.org/t/pitch-scope-parameters/91831 "[Pitch] Scope parameters")

**核心内容与动机：** 提议在类型和函数的泛型参数列表中加入 **scope** 参数，更精确地表达非逃逸值依赖哪一段数据的生命周期，改善 **Span** 等借用视图的组合能力。

**主要设计：** 例如下列草案签名让输入、输出共享同一作用域：

```swift
func firstHalf<scope data, T>(_ s: Span<data, T>) -> Span<data, T> {
    // 返回依赖同一数据作用域的视图
    ...
}
```

也可通过 `scope s` 或推断省略显式参数。原帖用字节匹配器说明：匹配结果应依赖被搜索的数据，而不必受匹配器自身生命周期约束；这也有望部分推进容器支持 **~Escapable** 元素。

**讨论亮点：** Joe Groff 关注泛型参数的作用域边界、库演进时增减作用域参数的兼容性，以及借用访问器与协程产出值的生命周期表达。

**简要点评：** 这是生命周期模型的重要探索，但作者明确表示尚远未进入正式评审，语法和语义仍会变化，并需拆分为多个增量提案。

### 5、为 Swift System 增加套接字地址与名称解析

作者：Michael Ilseman、Karoy Lorentey（发帖：Michael Ilseman） ｜ 发布日期：2026-12-14
[阅读原帖](https://forums.swift.org/t/pitch-socket-addresses-and-name-resolution/91699 "[Pitch] Socket addresses and name resolution")

**核心内容与动机：** **SYS-0020** 草案为 **Swift System** 的套接字系列补充地址与名称解析能力，减少手动处理 C 地址结构、网络字节序和解析结果内存释放的跨平台代码。

**主要设计：** 引入 **SocketAddress** 及 IPv4、IPv6、Unix 域视图，封装底层 C 结构；统一 IP 文本解析与打印，并通过 `resolve`、`reverseLookup` 包装 **getaddrinfo** 和 **getnameinfo**，将结果复制为 Swift 值。**NetworkInterface** 提供接口名称与索引查询，实际的 `bind`、`connect`、`accept` 等操作留待后续提案。

**讨论亮点：** 社区集中讨论它与 **swift-networking-types** 的地址类型是否重复。支持分层的观点强调 System 面向系统调用封装及 NIO 等底层库；另一方则希望复用通用地址类型，避免生态割裂。

**简要点评：** 跨平台封装能显著降低底层网络开发成本，但与通用网络类型的职责划分和互操作方式仍值得继续明确。

## 推荐博文

以下三篇文章非常值得一读，适合本周「提升技能 + 开阔思路」：

[Swift社区动态：2026年12月版](https://www.swift.org/blog/whats-new-in-swift-december-2026/ "Swift社区动态：2026年12月版")

**摘要：** 这篇官方月度动态由边缘 AI 系统创业者 Mihai Chiorean 与 Apple 高级产品经理 Dave Lester 共同主笔，开篇是客座作者分享的实战经历：他把摩托车停在街边、架一台廉价摄像头监视动静，用运行在 NVIDIA Jetson Orin Nano 上的 Swift 应用读取视频流并跑 DeepStream 目标检测，与此前的 Python 版本相比帧率同为 21fps，但 CPU 占用减半、内存少用约 15%。生态方面，MCP 官方 Swift SDK 达到 1.0、mimalloc 内存分配器开始支持 Swift、Germ 团队分享了共享 Swift 核心改造消息应用的跨平台经验。包发布方面，swift-serialization 给出了令人鼓舞的早期数据——在 Vapor 中简单替换即可让解码快 20%–40%，Ada Engine 1.1.0 加入全局光照与 meshlet 渲染。提案板块涵盖刚通过的 SE-0569、SE-0568（任务取消域）、SE-0560、SE-0566，以及带修改通过的 SE-0567 宽松浮点运算符与 SE-0558 MutableSpan 批量更新。

[官方 Swift SDK for MCP 达成 1.0](https://www.swift.org/blog/swift-sdk-for-mcp-reaches-1.0/ "官方 Swift SDK for MCP 达成 1.0")

**摘要：** 这篇由 MCP 与 Swift SDK 维护者共同撰写的公告宣布，MCP 的官方 Swift 实现正式发布 1.0，被 MCP 项目列为 Tier 1 状态——发布当天即可跟进新特性、2 个工作日内分诊 issue、7 天内修复关键缺陷，并在官方一致性测试套件中客户端与服务端均取得满分。其设计处处体现 Swift 特色：Client、Server 与所有传输层都是 actor，处理器是 async 闭包，整个库在严格并发检查下编译；一份代码覆盖全部 Apple 平台与 Linux（含静态 Linux SDK）；类型贯穿始终，工具参数可解码进你自己的 Decodable 类型，结果则是任意 Encodable 值。除高层服务端 API 与无状态 HTTP 传输外，1.0 还实现了 Skills、MCP Apps、Server Cards、Tasks、多轮请求与 OAuth 2.1 等协议能力，并能在 macOS 26 及以上系统上把 MCP 与 Foundation Models 框架双向打通——同一套工具既能服务本地语言模型，也能服务远端 MCP 客户端。

[iOS 27 中如何把标签页从标签栏中独立出来](https://sarunw.com/posts/swiftui-tab-role-prominent/ "iOS 27 中如何把标签页从标签栏中独立出来")

**摘要：** 这篇来自 Sarunw 的技术博客解读了 iOS 27 新增的 TabRole.prominent 标签角色：给 Tab 传入 `role: .prominent` 即可让它脱离标签栏、独占尾端的一个圆形按钮，只显示图标而标题仍保留给 VoiceOver。文章提醒了几个容易踩的细节：该标签无论在代码中写在哪里都固定位于尾端，且全应用只能有一个——若标记两个，代码中靠前的那个会抢到圆形按钮；点击它仍会选中并展示内容，想模拟浮动按钮弹出 sheet 的效果，需要借助 onChange 把选中项改回原值；它还会从搜索标签手中夺走圆形按钮，即便已设置 `.tabViewSearchActivation(.searchTabSelection)`。此外，`.tint` 对其无效，想给图标上色得用 `.alwaysOriginal` 渲染模式，圆形背景则始终是纯玻璃质感。

## 关于我们

**Swift 社区** 是由 Swift 爱好者共同维护的技术组织，主要通过微信公众号运营。

我们专注于 **Swift 实战、SwiftUI、Swift 基础** 三大方向，每周为你带来精选内容与最新生态资讯。

**关注公众号：「Swift社区」**
后台回复 “进群” 即可加入开发者交流圈。

<img width="500" alt="Swift社区" src="https://user-images.githubusercontent.com/24238160/132703149-34121c6c-fd18-491c-a697-58a0fabf3060.png">

特别感谢 Swift社区 编辑部的每一位编辑，感谢大家的辛苦付出，为 Swift社区 提供优质内容，为 Swift 语言的发展贡献自己的力量。
