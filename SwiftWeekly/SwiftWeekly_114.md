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
> * **新闻和社区**：华尔街给苹果冠以新称号：“超级必需消费品股”！
> * **提案**：
> * **Swift 论坛**：
> * **推荐博文**：New Codable 独立成 swift-serialization 仓库、中大型 AI 项目的工程治理、从 Mac 上运行 Swift 的 Linux 容器

## 话题讨论




## 新闻和社区

### 苹果推出 FastFrames 实验模型，让 AI 生成视频支持低延迟实时交互

*2026 年 12 月 9 日｜来源：IT之家*

苹果研究人员开发了一个名为 FastFrames 的全新 AI 视频生成模型，旨在实现与 AI 生成视频的实时交互。

![](https://pics2.baidu.com/feed/377adab44aed2e73318bb6d210ec1b9985d6faea.jpeg@f_auto?token=63174a3a2f76cbb61448e40dd6ee5832)

如果你一直关注生成式 AI 与游戏领域的交叉发展，大概率对谷歌的 Project Genie 项目不陌生。该项目允许用户创建并探索虚拟世界，且这些世界能根据用户的操作实时生成。

从本质上讲，它允许用户通过提示词让模型生成一个新世界，随后用户拥有长达三分钟的时间在其中进行互动体验，之后会话结束。

这类技术的实际应用远不止于游戏领域，苹果的最新研究模型 FastFrames 也是如此。

在本月发表的一篇题为《FastFrames: Video Generation at Interactive Latency》（FastFrames：交互级延迟的视频生成）的研究论文中，苹果研究人员详细介绍了一个 AI 视频生成模型家族。该家族目前包含两个版本：拥有 140 亿参数的 FastFrames-L，以及拥有 13 亿参数的 FastFrames-S。

简而言之，这些模型能够以 480p 分辨率生成视频，且延迟足够低，足以支持交互体验，例如在虚拟环境中导航以及近乎实时地与物体进行互动。

在下方演示中，研究人员展示了将 FastFrames 优化方案应用于现有视频生成模型 LingBot 的效果：用户按键与镜头随之移动之间的延迟从 827 毫秒大幅缩减至仅 52 毫秒：

![](https://pics7.baidu.com/feed/eac4b74543a982267451edf51d6f03134890eb55.jpeg@f_auto?token=415a8f370031f0be23f3fd2642d7e887)

研究人员解释道，他们参考了此前的人机交互研究，该研究表明用户大约在延迟达到 50 到 60 毫秒时开始察觉到卡顿。基于此，他们将响应时间目标设定为 50 毫秒或更短，并在很大程度上实现了这一目标。

在单张 NVIDIA B200 GPU 上运行时，FastFrames-S 以仅 36 毫秒的响应时间超越了该目标；而较大的 FastFrames-L 单卡响应时间为 158 毫秒，未能达标。不过，当在 8 张 B200 GPU 上运行时，较大的模型实现了 45 毫秒的响应时间，而较小的模型响应时间则低至 14 毫秒。

与其他最先进的 AI 视频生成模型相比，FastFrames 在同等硬件上将响应延迟降低了高达 10.6 倍，同时实现了与同等规模模型相当甚至略胜一筹的视觉质量。

![](https://pics3.baidu.com/feed/0b55b319ebc4b745efe782fc5811a405888215ec.jpeg@f_auto?token=4e10df54fb8fb44c299fbc8054092332)

在一项盲测中，参与者被要求分别使用 LingBot 的原始版本和经 FastFrames 优化的版本在虚拟环境中导航。结果显示，苹果的优化版本在响应速度、可控性以及游戏适用性方面获得了更高评价；而在大多数测试中，两者在照片级真实感方面被评为不相上下。

![](https://pics0.baidu.com/feed/14ce36d3d539b6004bf9a0227fbd8f38c75cb774.jpeg@f_auto?token=a75794b9908e9ad4440c236ce15a261e)

正如研究人员在论文中所解释的，FastFrames 家族等自回归视频模型“是交互式视觉应用（如世界模拟、游戏以及机器人预测模型）中极具前景的媒介”。

当然，该模型仍有很大的提升空间，研究人员也承认了这一点。在未来的研究方向中，他们强调了以下几点：在不牺牲响应速度的前提下提高视频分辨率、改善生成环境的长期一致性，以及 —— 或许最有趣的是 —— 实现交互式视频模型在设备端（本地）运行。

注意到，苹果已在 GitHub 和 Hugging Face 上分别公开了源代码和模型权重。这意味着，只要具备相应的硬件条件，任何有兴趣的人都可以自行运行和体验这些模型。

如果你没有相应的硬件条件，研究人员还专门建立了一个项目主页，上面提供了大量 FastFrames 的实际运行案例供参考。

### 华尔街给苹果冠以新称号：“超级必需消费品股”！

*2026 年 12 月 8 日｜来源：金融界*

在人工智能投资回报受到华尔街质疑、科技股持续承压之际，苹果(AAPL.O)成为今年美股科技七巨头中表现最好的股票，年内涨幅接近 30%，市值超 5 万亿美元，位居全球首位。

在其最新研报中，华尔街投行 Evercore ISI 分析师阿米特·达里亚纳尼（Amit Daryanani）将苹果定义为科技行业的“超级必需消费品股”（Tech Super Staple）。他认为，苹果兼具必需消费品企业的经营稳定性、更强的每股收益增长能力，以及持续向股东返还现金的能力，足以支撑其估值溢价。

目前，苹果的未来 12 个月预期市盈率约为 36 倍，较过去十年 24 倍的平均水平高出 50%。11 月 27 日，其预期市盈率一度达到 37.3 倍，创 2007 年 12 月以来最高水平。

![](https://pics1.baidu.com/feed/b3fb43166d224f4a0267ee08bf0729409922d136.jpeg@f_auto?token=923484feb7eb9e9fadb1500d11b5b85a)

增长能力超过传统必需消费品巨头

达里亚纳尼认为，苹果的估值可以与沃尔玛、开市客等必需消费品巨头进行比较。这类企业拥有稳定的客户群体、可预测的收入和利润增长，以及持续产生自由现金流的能力，投资者通常愿意为这种确定性支付更高的估值溢价。

目前，沃尔玛的预期市盈率为 39.8 倍，开市客则达到 47.2 倍，均高于苹果。但从过去五个财年的经营表现来看，苹果的增长能力更强。

过去五个财年，苹果营收和每股收益年均增速分别为 8% 和 16%。相比之下，Evercore 追踪的包括沃尔玛、开市客、宝洁和可口可乐在内的主要消费品企业，同期营收年均增速为 7%，盈利年均增速为 7% 至 9%。

苹果的增长基础也在发生变化。达里亚纳尼认为，苹果的商业机会并不依赖每次新品发布都能引发“超级换机周期”，其关键在于当用户现有设备达到更换年限时，能否继续留住这些客户。

Evercore 的调查显示，目前 73% 的 iPhone 用户计划至少每两年更换一次手机，高于 57% 的历史平均水平。

该机构还预计，折叠屏 iPhone 的推出，到 2030 财年有望为苹果年度每股收益贡献 0.55 至 0.75 美元，并帮助抵消内存成本上涨带来的部分压力。

资本支出仅占营收 2%，自由现金流优势突出

相较于传统消费品巨头和其他大型科技公司，苹果更显著的优势在于自由现金流。

Evercore 数据显示，苹果能够将相当于其利润 95% 至 110% 的资金转化为自由现金流。过去五年，苹果自由现金流年均增长约 6%，接近主要消费品牌 0.6% 平均增速的十倍。

达里亚纳尼认为，市场低估了苹果自由现金流的增长能力，以及公司持续向股东返还现金的意愿。

在其他科技巨头大举投入人工智能基础设施建设之际，苹果用于实体设备和设施的资本支出仅占营收的 2%，而亚马逊、Alphabet、微软和 Meta 的这一比例介于 27% 至 54% 之间。

部分科技巨头为优先保障 AI 投资，已经暂停或缩减股票回购计划，苹果则于今年 4 月批准了新一轮 1000 亿美元的股票回购计划。

Mahoney 资产管理公司首席执行官肯·马奥尼（Ken Mahoney）表示，当市场承压、投资者开始质疑科技巨头巨额资本支出的投资回报时，资金自然流向了没有激进扩张 AI 基础设施支出的苹果。

高估值面临盈利增速放缓考验

苹果当前的估值水平仍面临盈利增长能否持续的考验。人工智能基础设施建设推动内存芯片需求激增，零部件价格上涨预计将侵蚀苹果的利润。

FactSet 调查显示，分析师预计苹果 2027 财年每股收益为 9.43 美元，较 2026 财年的 8.98 美元仅增长约 5%。《巴伦周刊》认为，苹果可能需要维持两位数的盈利增长，才能支撑目前的高估值。

Rational Equity Armor 基金投资组合经理乔·蒂盖（Joe Tigay）表示，投资者愿意为苹果、沃尔玛和开市客客户持续复购所带来的经营确定性支付溢价，但在苹果当前的估值水平下，投资者需要关注 iPhone 需求和服务业务增长能否推动盈利预期上调。

达里亚纳尼则认为，围绕苹果估值的讨论应更多聚焦于公司能够持续创造多少最终流向股东的现金，以及这种现金创造能力能否长期维持。

### 曝苹果考虑推出 AI 智能体版 App Store 下载 App 或自动安装配套 Agent

*2026 年 12 月 7 日｜来源：天极网*

12 月 6 日消息，据彭博社记者马克·古尔曼在最新一期《Power On》新闻通讯中报道，苹果公司已在进行内部讨论，考虑为人工智能助手打造专门的应用商店。其中一种设想是，用户从 App Store 下载一款 iPhone 应用时，与之配套的 AI 智能体也会自动安装到设备上，类似现在下载 App 时一并安装对应 iMessage 扩展的做法。

古尔曼提到，与 2007 年苹果为移动计算重新设计软件不同，公司内部似乎没有动力为 AI 时代重新设计 iOS。过去几年，苹果一直在现有基于应用的操作系统和界面中叠加 AI 技术与 Siri 功能，而非从根本上重新思考软件以适应新的计算范式。

![](https://pics1.baidu.com/feed/314e251f95cad1c887896cf74341df1bc83d5145.jpeg@f_auto?token=87ecaac0c52e20c7f306b2fd2b84f911)

报道称，苹果有财务上的理由保持谨慎。颠覆应用以支持 AI 智能体，可能危及其每年超过 200 亿美元的 App Store 业务;苹果与谷歌的搜索协议每年也带来约 200 亿美元收入，若用户从 Safari 搜索转向 AI 查询，这一安排将面临更大压力。在隐私政策立场与开发真正具备能力的 AI 功能之间取得平衡，一直是苹果面临的挑战。

古尔曼认为，随着 AI 智能体逐渐具备自主执行任务的能力，延续近 20 年的应用图标、通知和多任务切换机制都可能面临改变。未来用户拿起 iPhone，看到的或许是手机已代为完成的任务、当天需要处理的事项以及重要邮件和消息的摘要。此前有消息称，苹果正在开发自己的 AI 智能体，对标 Meta Muse、ChatGPT Dots 等产品，但目前推进的方案仍未涉及对 iOS 的根本性重构。

## 提案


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
