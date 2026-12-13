## 前言

嗨，Swift 社区的小伙伴们 👋

这是 **Swift 编辑组自主整理的第一百一十四期周报**。经过一段时间的打磨，目前周报的各个模块已经逐步稳定下来，也越来越贴近大家的阅读习惯。

如果你对内容选题、结构安排或呈现方式有任何建议，**非常欢迎在文末留言**，你的反馈会直接影响后续周报的方向。

Swift 周报已在 GitHub 开源：
[https://github.com/SwiftCommunityRes/SwiftWeekly](https://github.com/SwiftCommunityRes/SwiftWeekly)

欢迎提交 issue、投稿或推荐内容。目前计划 **每两周发布**，也非常欢迎志同道合的朋友加入编辑组。

命运不会主动馈赠你想要的一切，每一次坚持和付出，才能抓住心中想要的光。👊👊👊

> **本期精选速览**
>
> * **新闻和社区**：华尔街给苹果冠以新称号："超级必需消费品股"！
> * **提案**：@once 一次性闭包、不可复制值动态转换等 3 项审查中，另有 3 项通过
> * **Swift 论坛**：SwiftPM 二进制归档校验工具 SwiftGuard、OnDevice AI 端侧推理预览、Cell 类型人机工程学改进
> * **推荐博文**：New Codable 独立成 swift-serialization 仓库、中大型 AI 项目的工程治理、从 Mac 上运行 Swift 的 Linux 容器

## 话题讨论

**AI Agent 会取代传统 App 吗？**
苹果据报道正在探索 AI Agent 版 App Store，让 Siri 能够调用第三方 App 的专属 Agent。但这种延续传统 App 生态的方式，真的是 AI 时代的最佳选择吗？

1. 会，AI Agent 将取代大部分 App
2. 不会，AI Agent 只是 App 的辅助功能
3. 两者共存，形成新的应用生态
4. 未来将出现全新的 AI 原生操作系统

欢迎在留言区写下你的选择和理由，**下期周报将公布投票结果与读者观点摘要**。

**上期投票结果：**

![](https://files.mdnice.com/user/38782/11d7a55f-c598-47c3-9b2c-fd820b5ed2dc.jpg)

上期「苹果 AI 追赶快慢」投票中，59% 的读者认为苹果输在起跑线、模型能力与第三方生态落后太多，28% 觉得一年一度的发布日历注定慢半拍，仅 9% 认可其隐私与系统权限护城河、3% 认为已经追上——整体偏悲观，多数人并不看好苹果的 AI 追赶前景。

## 新闻和社区

### 苹果推出 FastFrames 实验模型，让 AI 生成视频支持低延迟实时交互

*2026 年 12 月 9 日｜来源：IT之家*

苹果研究人员发布了一个名为 **FastFrames** 的 AI 视频生成模型家族，目标是让 AI 生成的视频能以极低延迟实现实时交互。成果已发表在题为《FastFrames: Video Generation at Interactive Latency》的论文中，源代码与模型权重也已在 GitHub 与 Hugging Face 公开。

![](https://files.mdnice.com/user/38782/8acd383c-9824-4b3c-84cd-bd578e891854.png)

**规格与目标**：模型分两档——140 亿参数的 FastFrames-L 与 13 亿参数的 FastFrames-S，能以 480p 分辨率生成视频。研究显示用户约在 50–60 毫秒延迟时开始察觉卡顿，因此团队把响应时间目标定在 50 毫秒或更短。

**实测数据**：在 LingBot 上应用优化后，按键到镜头移动的延迟从 827 毫秒大幅缩减到 52 毫秒。单张 NVIDIA B200 上，FastFrames-S 响应时间仅 36 毫秒（达标），FastFrames-L 为 158 毫秒（未达）；改用 8 张 B200 时，L 降至 45 毫秒、S 低至 14 毫秒。总体上，FastFrames 在同等硬件下把响应延迟降低多达 10.6 倍，视觉质量与同等规模模型相当甚至略胜。盲测中，优化版在响应速度、可控性与游戏适用性上获得更高评价。

**意义与展望**：研究人员认为这类自回归视频模型是交互式视觉应用（世界模拟、游戏、机器人预测）的潜力媒介。未来方向包括：在不牺牲响应速度的前提下提升分辨率、改善长时一致性，以及最令人期待的——在设备端本地运行。

### 华尔街给苹果冠以新称号："超级必需消费品股"！

*2026 年 12 月 8 日｜来源：金融界*

在 AI 投资回报受质疑、科技股承压之际，苹果成为今年美股科技七巨头中表现最好的股票，年内涨幅接近 30%，市值超 5 万亿美元、位居全球首位。华尔街投行 Evercore ISI 分析师阿米特·达里亚纳尼将其定义为科技行业的"超级必需消费品股"（Tech Super Staple）。

![](https://files.mdnice.com/user/38782/8fadd0d3-8fea-43c6-a6a7-cb4e422c897b.png)

**估值高企**：苹果未来 12 个月预期市盈率约 36 倍，较过去十年 24 倍均值高出 50%；11 月 27 日一度达 37.3 倍，创 2007 年 12 月以来新高。

**增长更胜传统消费巨头**：沃尔玛、开市客预期市盈率分别为 39.8 倍、47.2 倍，均高于苹果，但苹果增长更强——过去五个财年营收与每股收益年均增速分别为 8% 和 16%，而 Evercore 追踪的主要消费品企业同期仅 7% 和 7%–9%。其增长不依赖"超级换机周期"，关键在于用户到换机年限后能否留住；调查显示 73% 的 iPhone 用户计划至少每两年换机（历史均值 57%）。折叠屏 iPhone 预计到 2030 财年为每股收益贡献 0.55–0.75 美元。

**自由现金流是核心优势**：苹果能把相当于利润 95%–110% 的资金转化为自由现金流，过去五年年均增长约 6%，接近主要消费品牌 0.6% 增速的十倍。当其他科技巨头大举投入 AI 基建时，苹果资本支出仅占营收的 2%，远低于亚马逊、Alphabet、微软和 Meta 的 27%–54%，并于 4 月批准新一轮 1000 亿美元回购。

**隐忧**：分析师预计苹果 2027 财年每股收益 9.43 美元，较 2026 财年的 8.98 美元仅增长约 5%；《巴伦周刊》认为需维持两位数增长才能撑住当前高估值。

### 曝苹果考虑推出 AI 智能体版 App Store，下载 App 或自动安装配套 Agent

*2026 年 12 月 7 日｜来源：天极网*

彭博社记者马克·古尔曼在《Power On》通讯中透露，苹果正内部讨论为 AI 助手打造专门的应用商店。其中一种设想是：用户从 App Store 下载一款 iPhone 应用时，与之配套的 AI 智能体也会自动安装，类似现在下载 App 时一并安装对应 iMessage 扩展的做法。

古尔曼指出，与 2007 年为移动计算重新设计软件不同，苹果内部似乎没有动力为 AI 时代重构 iOS——过去几年一直在现有操作系统上叠加 AI 与 Siri，而非从根本上重想软件范式。

![](https://files.mdnice.com/user/38782/3078f54c-bc92-4366-916f-87a8491e7a6d.png)

报道称苹果保持谨慎有财务理由：颠覆应用以支持 AI 智能体，可能危及每年超 200 亿美元的 App Store 业务，以及与谷歌搜索协议每年约 200 亿美元的营收。古尔曼认为，随着 AI 智能体具备自主执行任务的能力，延续近 20 年的应用图标、通知与多任务切换机制都可能改变——未来用户拿起 iPhone，看到的或许是手机已代为完成的任务与重要信息摘要。苹果正在开发对标 Meta Muse、ChatGPT Dots 的自有 AI 智能体，但目前方案仍未涉及对 iOS 的根本性重构。

## 提案

### 通过的提案

[SE-0566](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0566-infer-result-builder-generics.md "SE-0566")
**推断结果构建器的泛型参数** 提案已通过审查。

该提案此前已在 **第一百一十二期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0563](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0563-improve-interaction-between-at-main-and-top-level-code.md "SE-0563")
**改善 @main 和顶级代码之间的交互** 提案已通过审查。

该提案此前已在 **第一百一十二期周报** 的「正在审查的提案」模块中做过详细介绍。

[SE-0559](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0559-unicode-bidi-class.md "SE-0559")
**将 bidiClass 添加到 Unicode.Scalar.Properties** 提案已通过审查。

该提案此前已在 **第一百一十一期周报** 的「正在审查的提案」模块中做过详细介绍。

### 正在审查的提案

[SE-0570](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0570-merge-local-and-global-mirror-configuration.md "SE-0570")
**合并本地和全局镜像配置** 提案正在审查。

SPM 支持本地（每个项目）和全局（每个用户）镜像配置。然而，当存在本地配置时，任何全局配置都会被忽略。通过这个建议，配置被合并，这样本地和全局配置都可以用于同一项目。

[SE-0571](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0571-called-once-functions.md "SE-0571")
**@once 功能** 提案正在审查。

本提案为执行一次的闭包引入了 `@once` 属性，为最多执行一次的闭包引入了 `@callable(once)`。使执行语义对编译器可见，使其能够诊断这些函数的不正确使用，并使这些闭包安全地使用不可复制的捕获和 `sending` 不可 `Sendable` 的捕获。

[SE-0572](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0572-dynamic-casting-of-noncopyable-values.md "SE-0572")
**不可复制值的动态转换** 提案正在审查。

扩展对不可复制值的支持：

* 借用（非破坏性）`type(of:)`
* 借用（非破坏性）`is` 类型测试
* 转换和转换模式只有在转换成功时才会消耗源值，包括在 `switch`、`if case`、`if let`、`guard let` 和其他相关上下文中。
* 不可复制的类型可以用作转换或模式匹配的来源或目的地。
* 可复制类型的行为完全相同。

## Swift论坛

### 1、发布前如何检查 SwiftPM 二进制归档

作者：Afnan（saidi19） ｜ 发布日期：2026-12-13
[阅读原帖](https://forums.swift.org/t/how-do-you-check-a-swiftpm-binary-archive-before-tagging-a-release/91650 "How do you check a SwiftPM binary archive before tagging a release?")

作者介绍了面向 **SwiftPM binary target** 的开源工具 **SwiftGuard**：针对 ZIP 可读取、校验和正确但 **XCFramework** 目录为空的情况，将本地归档与指定的清单声明对照，检查 ZIP 完整性及各切片的二进制文件，无需解压或执行 `Package.swift`。工具需要 Node.js 22+ 与 Python 3.9+。

讨论强调，应从最终 ZIP 计算校验和，并通过发布 URL 重新下载核验，再用实际消费者项目构建。作者随后验证：缺少函数实现的框架仍能通过归档检查，只有调用该函数时才会链接失败；同时补充了 macOS 版本化框架符号链接、额外外层目录和缺失切片的测试。**点评：** 校验和、归档结构与消费端构建分别验证不同问题，组合起来才能提高二进制发布的可靠性。

### 2、macOS 系统音频权限检测与 FoundationModels 误拒绝问题

作者：Arun（iamarunbrahma）；回帖：oozoofrog ｜ 发布日期：2026-12-11；回帖日期：2026-12-13
[阅读原帖](https://forums.swift.org/t/catapdescription-denied-permission-detection-and-foundationmodels-false-refusals-on-macos/91609/2 "CATapDescription denied-permission detection and FoundationModels false refusals on macOS")

作者在语音转文字应用中遇到两类边界情况：用户拒绝系统音频录制权限后，**CATapDescription** 对应的 process tap 创建仍返回 `noErr`，音频回调却只有零值；**FoundationModels** 对用户选中文本执行简单改写时，也可能误触发拒绝。当前做法是检查至少一秒采样的峰值是否低于 −60 dBFS，并使用 `.permissiveContentTransformations`，在特定生成错误发生时回退到本地模型。

所链接回帖认为，公开的 Core Audio tap 属性没有授权状态，也未发现系统音频录制对应的公开权限预检接口，建议在录制开始数秒内持续收到全零缓冲时就提示用户检查系统设置。**FoundationModels** 的误拒绝尚无后续解答。**点评：** 信号检测只能提示可能的权限问题，无法可靠区分拒绝授权与真实静音，界面提示应保留这种不确定性。

### 3、OnDevice AI 推出 SwiftPM 端侧推理集成预览

作者：Kingsley John Nwankwo（sirKings） ｜ 发布日期：2026-12-13
[阅读原帖](https://forums.swift.org/t/ondevice-ai-alpha-swiftpm-integration-for-mobile-on-device-inference/91646/1 "OnDevice AI alpha: SwiftPM integration for mobile on-device inference")

采用 Apache-2.0 许可的 **OnDevice AI** 发布实验版本 `0.1.0-alpha2`，通过 **SwiftPM** 提供预编译框架，供移动应用接入端侧 AI。开发者选择 `OnDeviceAIApple` 产品后，在启动时配置 Apple provider、输出 token 上限及仅本地执行的路由策略即可开始集成。

作者特别说明，可取消流式回调桥接对象及操作对象需要保持存活，直到 `onFinished` 确认清理完成，取消后也一样。实际 **Foundation Models** 生成要求 iOS 26+、符合条件的 Apple Intelligence 硬件与设置，以及已就绪的模型；iOS 17 的部署目标不代表具备推理资格。共享运行时使用 Kotlin，结构化输出、会话与检索尚无完整的 Swift `Codable`／`async` 封装。目前帖子主要征求安装、取消生命周期和 Swift API 反馈，尚无回帖。**点评：** 适合验证接入流程，采用前需重点评估 Swift 接口覆盖范围与 alpha 阶段的变更成本。

### 4、Kalends：支持事件重叠布局与拖拽改期的 SwiftUI 日历

作者：Legal Research Laboratory（lawlabs） ｜ 发布日期：2026-12-12
[阅读原帖](https://forums.swift.org/t/kalends-swiftui-calendar-views-with-overlap-layout-and-drag-to-reschedule/91640/1 "Kalends: SwiftUI calendar views with overlap layout and drag-to-reschedule")

团队将为 LawMatic Calendar 开发的 **Kalends** 以 MIT 许可发布为 **Swift Package**，为 iOS 和 macOS 提供日、周、月、年日历视图，便于已有事件数据源的应用接入日历界面。

演示展示了两个时间重叠的会议如何同时保留可见标题，以及在 iPhone 上拖动会议调整时间、在 Mac 上呈现同一周的效果。组件负责事件布局并报告用户请求的移动，由宿主应用决定是否保存以及如何保存；存储、同步和编辑逻辑由宿主管理。作者希望了解社区接入既有事件存储时最看重哪些事件或编辑 API，目前尚无回帖。**点评：** 这一职责划分有利于复用现有业务模型，评估时可优先检查拖拽回调能否对接应用的校验和持久化流程。

### 5、改进 Cell 类型的人机工程学设计

作者：Alejandro Alonso、Doug Gregor；发帖：Alejandro Alonso ｜ 发布日期：2026-12-11
[阅读原帖](https://forums.swift.org/t/pitch-ergonomic-improvements-to-cell/91611/1 "[Pitch] Ergonomic improvements to Cell")

这份仍处于 **pitch**、等待实现阶段的草案，旨在改善 SE-0556 引入的 **Cell／MutableCell** 在别名内存与 C 互操作中的使用体验。现有代码需反复访问 `.value`，且包装类型缺少底层值的协议遵循，导致泛型比较和批量更新较为繁琐。

方案拟为两类 Cell 增加有条件的 **Equatable、Comparable、Hashable** 遵循，为 `MutableCell` 增加部分字面量协议遵循，并让 `ExpressibleBy*Literal` 支持 `~Copyable` 与 `~Escapable` 类型；同时为 `Span<MutableCell<T>>` 增加交换、批量复制、移动和填充等操作，补充字节场景的原始内存重载。

讨论中，Slava Pestov 指出数组与字典字面量协议仍要求元素可复制，建议考虑将两者移出草案。作者也提醒：别名存储可能在两次读取间变化，因此比较和哈希不能假定底层值稳定；新增条件遵循还受运行时可用性限制。**点评：** 方案有望减少底层互操作的样板代码，但便利 API 仍需明确表达别名访问与复制语义，不能据此推断获得了同步保证。

## 推荐博文

以下三篇文章非常值得一读，适合本周「提升技能 + 开阔思路」：

[New Codable 独立成 swift-serialization 仓库](https://forums.swift.org/t/new-codable-now-lives-in-swift-serialization/91400 "New Codable 独立成 swift-serialization 仓库")

**摘要：** 这条来自 Foundation 团队的公告宣布，此前在 `experimental/new-codable` 分支上预览的 New Codable 正式独立成专属仓库 `swiftlang/swift-serialization`，首个版本 0.0.1 原样导入分支代码并保留完整提交历史。这个项目的目标是提供一个全面优于 Codable 的替代方案：CPU 与内存开销更低、兼容 Embedded Swift、通过宏提供代码生成以减少手写实现的必要，并允许面向格式的专用接口而非受限于有限的基础类型。值得注意的是它完全不依赖 Foundation，只需要标准库、swift-collections 与用于宏的 swift-syntax，要求 Swift 6.4 及以上、Apple 平台需 OS 27；未来目标是覆盖 Darwin、Linux、Windows、Android、WebAssembly 与嵌入式环境。仓库还新增了基于 package-benchmark 的独立基准包，用于将新的 JSON 实现与 Foundation 的 JSONEncoder/JSONDecoder 做对比。

[中大型 AI 项目的工程治理（上）](https://onevcat.com/2026/12/surviving-large-codebases-1/ "中大型 AI 项目的工程治理（上）")

**摘要：** 这篇来自王巍 (onevcat) 的杂谈长文（上篇）探讨了一个在 AI 深度参与写代码之后愈发突出的问题：当项目有效代码量达到十万乃至百万行级别时，如何避免开发与维护走向失控。作者直言，即便小项目可以整体交给 AI，中大型项目仍然需要工程化的方法，否则会迅速陷入代码腐烂。他梳理出几条典型腐烂路径——聊天驱动开发（CDD）、过度 review 导致的过度防御、拆分不及时牵一发动全身、代码与决策漂移，并提出三组对策：用 `docs/ai` 这类决策锚点把讨论结果持久化、把大 feature 切成若干可独立验收的交付切片、以及分离讨论阶段与委托执行阶段。文中还给出「认知四象限」作为讨论前的校准框架，以及在 agent 动手前先自己做方案、把 spike 这类脏活前置等具体技巧。

[从 Mac 上运行 Swift 的 Linux 容器](https://forums.swift.org/t/running-swift-in-linux-containers-from-a-mac-docker-orbstack-colima-and-apples-container/91529 "从 Mac 上运行 Swift 的 Linux 容器")

**摘要：** 这篇论坛实战指南讨论了一个服务端 Swift 开发者绕不开的问题：本地构建在 macOS，部署却在 Linux，而两者并非同一平台——Foundation 行为不同、文件系统区分大小写、C 库从 Darwin 换成 glibc、CPU 架构也可能与笔记本不一致。作者认为 Linux 容器是弥合这道鸿沟最经济的手段：既能获得部署一致性、提前暴露平台差异，又能锁定确切的 Swift 版本而无需污染本机环境。文章对比了 macOS 上的四种运行方式——Docker Desktop、OrbStack、Colima 与苹果开源的 `container` 工具（后者用 Swift 编写、针对 Apple Silicon 优化，每个容器独占轻量级虚拟机），并演示了官方 Swift 镜像的用法、多阶段 Dockerfile 构建服务端二进制，以及若干容易踩坑的 Linux 特有陷阱。

## 关于我们

**Swift 社区** 是由 Swift 爱好者共同维护的技术组织，主要通过微信公众号运营。

我们专注于 **Swift 实战、SwiftUI、Swift 基础** 三大方向，每周为你带来精选内容与最新生态资讯。

**关注公众号：「Swift社区」**
后台回复 “进群” 即可加入开发者交流圈。

<img width="500" alt="Swift社区" src="https://user-images.githubusercontent.com/24238160/132703149-34121c6c-fd18-491c-a697-58a0fabf3060.png">

特别感谢 Swift社区 编辑部的每一位编辑，感谢大家的辛苦付出，为 Swift社区 提供优质内容，为 Swift 语言的发展贡献自己的力量。
