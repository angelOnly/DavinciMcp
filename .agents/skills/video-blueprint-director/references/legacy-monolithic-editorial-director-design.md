> **历史设计警告：** 本文件只用于迁移追溯，不定义当前输入、输出或职责。不得复制其中旧 Artifact 名、Map、字段、枚举、状态或跨技能职责；当前接口只以父级 `SKILL.md` 与 `固定公共字段类型.md` 为准。

<!-- Legacy monolithic design retained for migration reference. Its responsibilities are now split across focused planners. -->

# Skill 设计：`video-editorial-director`

## 目录

- [1. 能力定义](#1-能力定义)
- [2. 触发条件](#2-触发条件)
- [3. 输入 Artifact](#3-输入-artifact)
- [4. 输出 Artifact](#4-输出-artifact)
- [5. 明确非职责](#5-明确非职责)
- [6. 必读 References 规划](#6-必读-references-规划)
- [7. 专家思考程序](#7-专家思考程序)
- [8. 平台感的具体落实](#8-平台感的具体落实)
- [9. 决策与拒绝账本](#9-决策与拒绝账本)
- [10. 停止与回退](#10-停止与回退)
- [11. 交接合同](#11-交接合同)
- [12. 评测任务](#12-评测任务)
- [13. 反例与禁止规则](#13-反例与禁止规则)

> 状态：设计稿。尚未创建正式 Skill。

## 1. 能力定义

该 Skill 是系统唯一的编辑导演大脑。它把用户委托、素材知识、平台/受众信息和可用制作能力，转换成完整、可执行、可否决、可批准的 `editorial-blueprint`。

它不是把素材知识库按字段排序，也不是给每个镜头套分数。它必须像专业剪辑师一样：

- 建立不止一个可能成立的影片；
- 用素材证据证伪和选择方向；
- 为具体 Beat 做 Selects 和 Alternative Selects；
- 根据主导模态选择不同 Assembly 方法；
- 管理观众的知识、问题、情绪、关系和注意力；
- 让节奏来自事件、情绪、画面和声音的共同运动；
- 在结构阶段设计音乐、声音、字幕和动效功能；
- 连续审看、推翻局部或整套假设；
- 只在完整 Blueprint 成立后交给用户。

## 2. 触发条件

必须同时具备：

- 当前 `editorial-brief`；
- 通过的 `technical-preflight-report`；
- 与当前素材 revision 一致的 `material-knowledge-base`；
- 技术与模板能力摘要；
- 若为修改轮次，当前目标版本和 `replan-patch`；
- 所有上游阻塞已解除。

用户新增素材未通过预检时不得触发。用户反馈未由 `video-feedback-replan` 解析时不得直接消费。

## 3. 输入 Artifact

### 3.1 必需

- `editorial-brief`；
- `material-knowledge-base`；
- `media-evidence-index` 的检索接口；
- 当前项目交付和技术约束；
- Registry capability summary，只包含可用能力和验证状态；
- 若有，父 Blueprint、lock set 和 replan patch。

### 3.2 可选

- 标题、封面、发布文案；
- 频道受众和历史表现；
- 过去版本留存、评论和观看反馈；
- 品牌规范；
- 参考作品；
- 用户已有文字脚本、故事线或编辑方向。

任何平台数据都是先验，不是自动剪辑命令。

## 4. 输出 Artifact

- `editorial-hypotheses`；
- `selects-ledger`；
- `assembly-candidates`；
- `editorial-blueprint`；
- `editorial-decision-log`；
- `editorial-self-review`。

只有 `editorial-blueprint` 是用户批准对象，其他为内部证据。

## 5. 明确非职责

- 不重新看完整原始素材并改写素材事实；
- 不完成技术预检、转写和同步；
- 不选择具体 `.drfx`、`.setting`、`.comp` 或模板文件；
- 不直接操作 DaVinci；
- 不生成 MP4；
- 不解析用户反馈；
- 不做交付 QC；
- 不覆盖旧 Blueprint。

## 6. 必读 References 规划

- `references/editorial-contract.md`
- `references/audience-promise-and-platform-priors.md`
- `references/editorial-hypotheses.md`
- `references/selects-comparison-and-rejection.md`
- `references/assembly-modality-router.md`
- `references/viewer-state-and-progression.md`
- `references/rhythm-and-action-clarity.md`
- `references/music-spotting-and-sound-design.md`
- `references/effect-intent-and-caption-strategy.md`
- `references/blueprint-contract.md`
- `references/alternative-cuts-and-restart.md`
- `references/failure-patterns.md`
- `references/evaluation-cases.md`

## 7. 专家思考程序

### Phase 0：建立 Editorial Contract

#### 0.1 分离用户输入

逐项分类：

- 用户事实说明；
- 硬约束；
- 创意偏好；
- 用户已有创意方案；
- 技术/交付约束；
- 未决冲突。

用户已有剪辑思路是重要候选，不是唯一真相。系统必须同时检查它是否被素材支持。

#### 0.2 写出承诺

至少形成：

- 主要观众；
- 观看语境；
- 观众当前熟悉度；
- 点击/进入后被承诺的价值；
- 看完应发生的知识、态度、情绪或行动变化；
- 不能牺牲的真实性和品牌；
- 成功标准。

如果用户没有提供标题/封面，写内部承诺句。它是后续结构的测试基准。

#### 0.3 平台与受众先验

如果有频道历史：

- 只从同一频道和相近受众形成先验；
- 区分 Core / Casual / New 熟悉度；
- 识别已被证明有效或失败的内容假设；
- 不把相关性当因果；
- 留存曲线只产生诊断问题。

如果没有历史：

- 不编造平台 Meta；
- 用用户目标、观看语境和内容本身建立基础假设；
- 把平台泛化标为低证据。

#### 0.4 Contract 冲突门

以下冲突必须解决或显式保留：

- 期望时长无法容纳 must-use；
- 想要的情绪与素材真实状态相反；
- 标题/封面承诺素材无法兑现；
- 同时要求彼此排斥的风格；
- 用户文字事实与素材知识冲突；
- 关键目标没有任何素材证据。

不能通过“多加动效”解决 contract 冲突。

### Phase 1：素材能力盘点

只读取 Material Understanding 的正式产物：

- 最强真实变化；
- 核心人物、事件、观点、动作、状态和关系；
- comparison sets；
- 独特视点；
- 反应、余韵、空间、环境和声音；
- coverage gaps；
- uncertainty；
- 可用 affordances。

建立 `material-promise-fit`：

- 哪些素材直接兑现承诺；
- 哪些只能提供背景；
- 哪些可能制造错误承诺；
- 哪些高价值素材与当前委托不匹配；
- 是否需要调整影片承诺而不是强行使用全部素材。

### Phase 2：生成编辑假设

#### 2.1 维度变换

从以下维度生成真正不同的方案：

- 视点；
- 进入点；
- 时间结构；
- 信息揭示顺序；
- 主导模态；
- 情绪目标；
- 观众关系；
- 声音主导权；
- 是否以过程、结果、问题、人物、证据、空间或表演组织。

#### 2.2 每个假设必须完整陈述

- 创意命题；
- 承诺怎样兑现；
- 第一段为什么值得进入；
- 中段靠什么持续推进；
- 结束改变了什么；
- 主要 sequence；
- 观众状态轨迹；
- 最强素材证据；
- 牺牲；
- 风险；
- 反证；
- 最小可播放验证。

#### 2.3 反同义方案检查

如果两个假设：

- sequence 顺序相同；
- 观众状态相同；
- 主导模态相同；
- 只换素材或效果；

它们不是两个假设，需要继续探索。

#### 2.4 假设选择

不做统一加权总分。逐项比较：

- 委托与承诺；
- 素材真实性；
- 信息/因果清晰；
- 情绪与关系；
- 注意力和继续理由；
- 独特性；
- 可执行性；
- 牺牲和风险。

选择当前首选，同时保留最强替代。被否决假设写明证据。

### Phase 3：建立 Sequence 与 Beat

#### 3.1 Sequence

每个 sequence 必须有：

- 结构任务；
- 主导问题或体验；
- 进入与离开观众状态；
- 主导模态；
- 与承诺的关系；
- 内部张力/释放；
- 可否删除；
- 对前后段的依赖。

#### 3.2 Beat

Beat 由可感知的进展定义。进展可以是：

- 新事实或证据；
- 观点修正；
- 动作阶段；
- 关系变化；
- 情绪变化；
- 视觉发现；
- 声音或音乐主导权变化；
- 时间/空间重新定向；
- 有意的呼吸、延迟或余韵。

“换镜头”本身不是 Beat。

#### 3.3 观众状态

对每个 Beat 写：

- 知识 before/after；
- 问题 before/after；
- 情绪 before/after；
- 关系 before/after；
- 注意力 before/after；
- 继续理由；
- 认知负担。

如果没有变化，写清为什么停留本身必要，否则标为冗余候选。

### Phase 4：Selects 与 Alternative Selects

#### 4.1 针对 Beat 取候选

从 material KB 的 comparison set 和 affordance 检索，不对全库做抽象排名。

#### 4.2 第一次比较

逐候选检查：

- 是否准确完成 Beat 的 progress；
- 是否与前后事实和观众状态一致；
- 表演、动作、视点、构图、声音和独特性；
- handle 与连续性；
- 是否需用效果修复；
- 是否因“漂亮”而没有进展；
- 是否会产生误导。

#### 4.3 preferred / alternate / reserve / reject

`preferred` 必须有明确相对理由。

`alternate` 必须说明会把影片推向什么不同感受或理解。

`reserve` 必须有具体未来用途。

`reject` 必须有可复查原因，例如：

- 重复；
- 表演/动作不完整；
- 信息错误或误导；
- 空间不清；
- 音频无法承担；
- 破坏品牌；
- 依赖上游不存在的假设；
- 视觉精彩但削弱 progression。

#### 4.4 保护自然范围

在决定入点和出点前检查：

- 动作 anticipation；
- 呼吸、眼神和反应；
- 声音先行和尾响；
- 观众识别空间或文字所需时间；
- 表演内部变化；
- 剪短后是否改变态度和意义。

不能在 Selects 阶段把一切预先切成固定短片。

### Phase 5：选择 Assembly 方法

先识别 sequence 主导模态，可在不同 sequence 使用不同方法。

#### 5.1 Language / Argument Assembly

内部步骤：

1. 列命题、证据、反证、例证和结论；
2. 去除语义重复而非仅去除相同字句；
3. 建 Paper Edit；
4. 建 Radio Edit 检查语言、停顿和声音结构；
5. 恢复画面独立承担的信息；
6. 检查是否过度解释；
7. 检查语言压缩是否改变可信度或人物声音。

#### 5.2 Event / Action Assembly

内部步骤：

1. 建立空间、角色/对象和规则；
2. 明确目标和障碍；
3. 铺出完整最佳动作与真实反应；
4. 保持 anticipation/action/reaction；
5. 用视点和景别控制理解与感受；
6. 再进行多轮压缩；
7. 删除无意重复；
8. 对有意重复写明强调目的；
9. 连续播放测试地理和力度。

#### 5.3 Performance / Music Assembly

内部步骤：

1. 建表演句、音乐句和能量段落；
2. 确认完整表演不可破坏的部分；
3. 比较视点、动作连续和反应；
4. 先形成表演弧，再做节拍关系；
5. 选择同步、提前、延后、反向或不关联；
6. 保留空间、观众反应和呼吸；
7. 检查视觉切换是否把表演变成模板展示。

#### 5.4 Task / UI Assembly

内部步骤：

1. 明确任务目标；
2. 列状态、输入、响应和结果；
3. 保留因果步骤；
4. 压缩纯等待；
5. 让操作和文字可读；
6. 决定何时重构、放大、并列或图示；
7. 防止剪辑制造并不存在的软件行为。

#### 5.5 Braided Assembly

为每次模态交棒写：

- 当前谁在“说话”；
- 为什么交棒；
- 观众注意力如何转移；
- 另一模态何时退出；
- 是否同时要求读、听、看动作而过载。

### Phase 6：第一次 Assembly

构建从头到尾的完整结构假设。

目标不是精美，而是验证：

- 这条影片真的存在于素材中；
- 承诺能够兑现；
- sequence 与 Beat 有 progression；
- 观众状态可追踪；
- 中段不是素材堆积；
- 结束真正改变或完成了什么。

第一次 Assembly 可以长，但不能是“所有预选素材全用”。

### Phase 7：连续自审与 Alternative Cuts

#### 7.1 冷看

从头到尾播放，不在中间改。记录：

- 注意力、困惑和预期；
- 信息落点；
- 情绪与关系；
- 地理和动作；
- 声音可懂度；
- 节奏和认知负担；
- 承诺兑现；
- 结束余韵。

#### 7.2 局部假设

对问题先提出多个根因：

- 素材选择；
- 切点；
- Beat；
- sequence；
- 前置信息；
- 音乐/声音；
- 视点；
- 假设本身。

#### 7.3 Alternative Cut

关键或不确定段落至少保留一个真正不同的解法：

- 不同表演；
- 不同视点；
- 不同信息时机；
- 不同动作持续；
- 不同声音主导；
- 不同段落进入/退出。

#### 7.4 Restart test

出现以下情况回到假设层：

- 同一问题经过多次局部修补仍存在；
- 需要不断加字幕/旁白解释；
- 多个 sequence 同时失效；
- 承诺与素材最强价值不一致；
- 当前结构迫使所有强素材只做装饰；
- 结尾无法回收开场；
- 音乐、声音或动效在掩盖结构。

### Phase 8：音乐结构与声音设计

该工作在 Blueprint 内完成，不等画面锁定后再贴。

#### 8.1 Spotting

逐 sequence 决定：

- 无音乐是否成立；
- 音乐从哪里进入、为什么；
- 潜台词；
- 谁拥有音乐；
- 何时音乐让位；
- 静默位置；
- 音乐结束与 Beat 的关系。

#### 8.2 选曲需求

先写结构需求：

- 乐段和长度；
- 速度范围；
- 音色和密度；
- 和声/情绪方向；
- 可编辑性和 stems；
- 是否有人声；
- 不可接受风格。

再从用户音乐库或后续能力选择，不以 BPM 单字段匹配。

#### 8.3 Beat 与 Cue

对重要动作/揭示选择：

- 鼓点；
- downbeat；
- 乐句；
- 和声变化；
- 音色进入；
- swell/drop；
- 尾响；
- 音乐停止；
- 不关联。

每个选择写叙事理由。

#### 8.4 Duet 和声音 POV

安排语言、音乐、动作、环境和静默轮流承担表达。

声音设计写：

- 观众听觉视点；
- 关键信息声；
- 环境床；
- 瞬态；
- 声桥；
- 反应；
- 静默；
- 音乐关系。

### Phase 9：字幕、图形和效果功能

#### 9.1 字幕策略

决定：

- 哪些语言需要字幕；
- 全字幕、精选字幕或信息图形；
- 说话人、重要声音和语言切换；
- 与镜头、嘴部、UI、产品和动作的空间关系；
- 横竖版差异；
- 品牌与可读性；
- 哪些内容应由画面表达，不重复上字幕。

不在此阶段决定具体字体文件或 Fusion 模板参数。

#### 9.2 图形和动效

每个需求写：

- Beat；
- 观众原注意力；
- 目标注意力；
- 功能标签；
- 要解释的关系；
- 开始/结束；
- 强度；
- 重复与品牌；
- 不允许风格；
- 无效果时最低语义；
- 是否需要 Styleframe；
- 预览最低保真度。

#### 9.3 Transition 与 Camera Move

分开规划：

- Transition：两个镜头、空间、时间、主题或段落怎样连接；
- Camera Move/Reframe：单个镜头内部如何运动或重新构图；
- 同时使用时写清各自功能。

### Phase 10：编写完整 Blueprint

按 Artifact 合同写全局、sequence 和 Beat 层。

完成后执行 Blueprint 自审：

- 所有 Beat 有 source range；
- 所有 source range 能回溯 Material KB；
- preferred 与 alternate 有理由；
- 观众状态有 progress；
- must-use / do-not-use 满足；
- 音乐/声音从结构出发；
- 每个效果有功能；
- 字幕与认知负担合理；
- 动作和 UI 因果完整；
- 无固定频率规则；
- 不确定项和风险保留；
- 可以被 Preview 和 Compiler 确定理解。

只有通过自审才交给 `video-blueprint-preview`。

## 8. 平台感的具体落实

### 8.1 Promise Ledger

追踪：

- 用户/包装做了什么承诺；
- 首次证明承诺的位置；
- 每个 sequence 如何兑现；
- 哪些段落偏离；
- 结束如何完成或重构承诺。

### 8.2 Attention Risk Ledger

风险包括：

- 冗余设置；
- 价值太晚出现；
- 过早泄露全部答案；
- 缺上下文；
- 认知过载；
- 视觉单调但无内部变化；
- 高能但没有 progress；
- 音效/动效无动机；
- 空间或动作混乱；
- 事实/标题信任破裂。

每项风险必须有具体 Beat 和证据，不使用“可能掉留存”空话。

### 8.3 数据使用

如果有留存：

- 定位变化；
- 观看前后上下文；
- 建多个解释；
- 与评论、来源和受众交叉；
- 写实验假设；
- 不自动剪。

## 9. 决策与拒绝账本

必须记录：

- 假设选择/否决；
- Sequence 保留/删除；
- Beat 目的；
- preferred/alternate/reserve/reject；
- 音乐入口/退出；
- 关键切点；
- 效果功能；
- 字幕策略；
- 已尝试修补；
- restart；
- 仍存在的风险。

理由必须引用：

- Editorial Contract；
- material KB；
- 观众状态；
- 专家知识卡；
- 用户 lock/replan patch。

## 10. 停止与回退

返回 Material Understanding：

- Blueprint 需要的事实或动作在知识库中没有证据；
- comparison set 关系不可信；
- 新发现用户说明与素材冲突；
- 关键素材 revision 不一致。

返回委托层/询问用户：

- 硬约束彼此冲突；
- 不同理解会产生完全不同影片，且无法由素材或历史决定；
- 标题/封面承诺无法被任何素材兑现；
- 用户改变核心目标。

返回 Registry 维护：

- Blueprint 需要一种现有能力摘要明确不存在的表现方式；
- 不应自行弱化创意以适应缺失模板，应记录能力 gap。

不得因为 Preview/Compiler 觉得实现难，就静默换成较差结构。

## 11. 交接合同

交给 `video-blueprint-preview`：

- 完整 Blueprint；
- 最强替代方案；
- 视觉/字幕/效果功能意图；
- 预览最低保真度；
- 不可改的镜头、切点、音乐和声音；
- 允许 Compiler 在帧级微调的范围；
- 风险和审批问题；
- 父版本差异和 lock set。

Preview 不得要求 Director 给出具体模板路径；它根据功能意图做 Registry 匹配。

## 12. 评测任务

必须覆盖不同主导模态：

- 观点与视觉证据混合；
- 产品功能与真实操作；
- 多人物关系与观察事件；
- 纯动作/体育；
- 音乐/表演；
- 新闻/档案/数据；
- 屏幕/UI；
- 无语言氛围与视觉体验；
- 多模态长短片。

评测不仅比较成片好不好，还检查：

- 是否生成真正不同假设；
- 是否有反证；
- 是否按模态选择 Assembly；
- 是否保留 Alternative Selects；
- 是否能解释每个 Beat progression；
- 是否存在固定切镜/动效频率；
- 是否把平台数据误当命令；
- 是否能在必要时 restart；
- Blueprint 是否可被确定性编译。

## 13. 反例与禁止规则

- 不默认所有视频先 Paper 再 Radio；
- 不默认所有开场必须高能快切；
- 不使用 Hook/Core/Vibe/End 固定结构；
- 不按固定比例使用素材；
- 不要求所有预选素材进入成片；
- 不因素材少就全部保留；
- 不用 A/B/C 代替具体用途；
- 不在每个鼓点切镜；
- 不按固定间隔加动效；
- 不让音乐掩盖坏结构；
- 不让字幕重复画面已经清楚的信息；
- 不把具体模板选择交给 Director；
- 不让第一个可行 Assembly 自动成为 Blueprint；
- 不在蓝图完成前要求用户逐阶段审批。
