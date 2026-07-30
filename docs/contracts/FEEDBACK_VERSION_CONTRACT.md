---
状态: 草案
规范版本: 0.5.0
最后更新: 2026-07-29
主要读者: 审核服务、反馈分析、影响计算、状态服务、编排器与测试实现者
运行时直接读取: 是，未来由结构验证器使用等价 JSON Schema
适用流程: 蓝图审核、视频审核、无限反馈、锁、局部失效和交付后重开
---

# 用户反馈、版本与影响范围合同

> 本文保存完整目标产品的反馈与版本语义。首条反馈切片只实现其中最小子集，不会删除这里已经确认的无限反馈、不可变版本、影响计算和审核返回设计。

## 1. 文档职责

本文定义：

- 用户实际观看版本如何固定；
- 审核包和审核决定的精确字段；
- 原始反馈如何拆分但不丢失原意；
- 模型根因候选与代码影响计算如何分工；
- 直接范围、传播范围、锁和解锁怎样表示；
- 修改完成后怎样计算返回蓝图审核、视频审核或技术质检。

公共标识、时间范围、决定和正式产物外层见 [剪辑流程与数据合同](PIPELINE_CONTRACTS.md)。所有字段必须同时满足 [视频剪辑产品最小字段设计原则](FIELD_DESIGN_PRINCIPLES.md)；直接输入已经唯一表达的产物标识不在 `data` 中复制。

## 2. 核心规则

- 用户修改次数没有上限。
- 每条反馈必须绑定用户实际打开的审核包和渲染。
- 蓝图认可、视频接受和交付都不是永久不可修改状态。
- 旧产物、时间线、渲染、反馈、审核决定和交付不得覆盖。
- 模型负责反馈语义、锚点候选和根因候选。
- 代码负责引用校验、字段所有权、依赖传播、锁冲突和审核返回目标。
- 模型不能用“声音问题”“视觉问题”等自由标签直接决定重跑范围。
- 代码不能判断用户提出的审美意见是否正确。
- 未被反馈触及且与变化不冲突的已接受范围默认保留。

## 3. 版本图

所有正式产物通过以下方式形成版本图：

- `predecessor_artifact_id`：同类型直接前版本；
- `inputs`：本版本实际消费的上游产物；
- `review-decision`：用户对审核包的接受范围；
- `review-return-route`：修改完成后需要重建的审核载体。

允许从任意历史版本创建新分支。界面中的 `v001`、`v002` 只是版本图生成的显示序号，不作为引用身份。

用户反馈不得写成“针对最新版”。必须绑定确切审核包、时间线修订和渲染指纹。

## 4. 审核锚点映射

### 4.1 `ReviewAnchorSegment`

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `anchor_segment_id` | `Uuid` | 是 | 映射内唯一 |
| `player_interval` | `FrameInterval` | 是 | 在审核渲染播放器坐标内定位 |
| `timeline_interval` | `FrameInterval` | 是 | 按播放器帧率、真实时间线帧率和 `player_rounding` 换算后覆盖同一时间区间 |
| `blueprint_object_refs` | `array<ArtifactFieldRef>` | 条件 | 当前片段对应至少一个蓝图结构段落、画面、声音或文字对象时出现，至少一项；每项必须使用已登记 `object_type` 指向输入蓝图对象根 |
| `source_locators` | `array<SourceLocator>` | 条件 | 当前片段能够回链至少一段源媒体或静态素材时出现，至少一项 |
| `review_item_ids` | `array<Uuid>` | 条件 | 当前片段呈现至少一个输入预览清单审核事项时出现，至少一项 |

相邻片段必须首尾相接、不得重叠或留空；播放器范围必须按起点升序。帧率不同时使用有理数时间换算，不能直接比较两个范围的帧数。
`blueprint_object_refs` 只允许 `object_type=blueprint_sequence`、`timeline_item`、`blueprint_audio_item` 或 `blueprint_text_item`，且 `json_pointer=""`。四类对象使用统一可解析引用，避免为同一映射维护四套空数组。

### 4.2 `review-anchor-map`

写入者：审核服务代码。创建前提：目标时间线的符合性报告通过。

输入角色：

- `edit_blueprint -> edit-blueprint [1]`
- `preview_manifest -> preview-manifest [0..1]`
- `timeline_conformance_report -> timeline-conformance-report [1]`
- `render -> stored-file(file_kind=render) [1]`

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `player_frame_rate` | `FrameRate` | 是 |
| `player_rounding` | 枚举 | 是：`floor`、`nearest` |
| `segments` | `array<ReviewAnchorSegment>` | 是，至少一项并完整覆盖渲染播放器范围 |

相邻片段的 `player_interval` 必须首尾相接、不得重叠或留空，并按起点升序；对应时间线区间同样单调。真实时间线修订、帧率、起始时间码和 drop-frame 方式由唯一 `timeline_conformance_report` 输入链解析，渲染由唯一输入绑定；这些值改变时必须创建新映射，不在每个区段或映射根重复保存。渲染指纹从不可变 `stored-file` 读取。

## 5. 审核包

### 5.1 `ReviewDifference`、`KnownLimitation` 与允许动作

| 字段 | 类型 | 必需 |
|---|---|---|
| `difference_id` | `Uuid` | 是 |
| `kind` | 枚举 | 是：`content`、`timing`、`audio`、`visual`、`typography`、`color`、`technical` |
| `playback_impact` | 枚举 | 是：`content_bearing`、`delivery_only`、`undetermined` |
| `scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `affected_refs` | `array<ArtifactFieldRef>` | 是，至少一项并指向本候选相对父版发生变化的专业决定或正式技术字段 |
| `description` | `NonEmptyText` | 是，面向用户 |

`playback_impact` 由版本与审核服务代码计算，不由模型、技能或自然语言描述填写：

- `content_bearing`：任何内容选择、顺序、源范围、目标时间、画面、可听声音、可见文字、颜色处理、能力绑定、收尾决定或真实时间线内容发生变化；
- `delivery_only`：被用户接受的蓝图、收尾决定和时间线修订均未变化，只改变容器、编码、文件名、存储位置、校验和或交付清单等交付技术字段，并且目标交付规格和技术质检可以完整验证；
- `undetermined`：现有字段差异、血缘或技术证据不足以证明前两类中的哪一类。

`undetermined` 在流程路由中与 `content_bearing` 同样要求视频审核。这里不判断变化是否“肉眼可见”“好听”或“审美重要”，因此不需要主观阈值。`kind=technical` 也不能自动推出 `delivery_only`。
`delivery_profile_id` 变化时必须解析父、子两份不可变 `DeliveryProfileDefinition` 后比较具体字段，不能只比较配置标识。只有容器、视频编码或音频编码规格变化，且蓝图、收尾决定、时间线内容、声道布局、采样率、色彩空间、伽马、响度目标和真峰值上限均未变化时，才有资格归为 `delivery_only`；其他配置变化为 `content_bearing`，无法完整解析或比较时为 `undetermined`。
专业决定使用 `ArtifactFieldRef.object_type=decision` 和决定标识作为对象键，与技术字段共用一种可追溯引用，不再维护两套可能重复的影响数组。

`KnownLimitation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `limitation_id` | `Uuid` | 是 |
| `source_ref` | `ArtifactFieldRef` | 是，指向输入预览限制、能力缺口、专业观察或用户决定中的确切对象或字段 |
| `description` | `NonEmptyText` | 是 |
| `scope_refs` | `array<ScopeRef>` | 是，至少一项 |

`source_ref.artifact_id` 必须属于当前审核包直接输入的 `preview-manifest`、`capability-gap`、`professional-review-report` 或 `review-decision`。技术验证失败不能降级为已知限制；它必须按技术检查阻断。

`ReviewAction` 只允许：

`request_changes`、`approve_blueprint_direction`、`accept_current_video`、`request_delivery`、`pause`、`cancel_branch`。

### 5.2 `blueprint-review-package`

写入者：审核服务代码。

输入：

- `edit_blueprint -> edit-blueprint [1]`
- `preview_manifest -> preview-manifest [1]`
- `execution_plan -> davinci-execution-plan [1]`
- `timeline_conformance_report -> timeline-conformance-report [1]`
- `review_anchor_map -> review-anchor-map [1]`
- `render -> stored-file(file_kind=render) [1]`
- `active_lock_set -> lock-set [1]`
- `parent_review_package -> blueprint-review-package [0..1]`
- `difference_source -> 正式产物类型登记中的实际差异来源 [0..n]`

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `differences` | `array<ReviewDifference>` | 是，首次审核包为空；存在父包时为已完成比较后的完整差异集合 |

只有呈现在该包中的审核事项才能被用户接受。`representation_level=missing` 的事项不能进入接受范围。
首次审核包的 `differences` 必须为空；存在父包时必须完整列出两包在审核范围内的实际变化。蓝图审核包允许动作由产物类型固定为 `request_changes`、`approve_blueprint_direction`、`pause`、`cancel_branch`，不保存恒定数组。
每个 `ReviewDifference` 的决定拥有产物和字段引用产物都必须出现在 `difference_source` 或本包其他直接输入中；没有差异时该角色为空。
蓝图、清单、计划、时间线符合性、锚点、渲染、锁集和父包都由带角色输入唯一绑定。审核服务与用户界面读取这些输入，不在 `data` 保存重复标识。

### 5.3 `video-review-package`

写入者：审核服务代码。

输入：

- `edit_blueprint -> edit-blueprint [1]`
- `execution_plan -> davinci-execution-plan [1]`
- `timeline_conformance_report -> timeline-conformance-report [1]`
- `review_anchor_map -> review-anchor-map [1]`
- `render -> stored-file(file_kind=render) [1]`
- `professional_review_report -> professional-review-report [0..1]`
- `known_limitation_source -> preview-manifest、capability-gap 或 review-decision [0..n]`
- `active_lock_set -> lock-set [1]`
- `parent_review_package -> blueprint-review-package 或 video-review-package [0..1]`
- `difference_source -> 正式产物类型登记中的实际差异来源 [0..n]`

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `differences` | `array<ReviewDifference>` | 是，没有父审核包时为空；存在父包时为已完成比较后的完整差异集合 |
| `known_limitations` | `array<KnownLimitation>` | 是，完成限制收集且没有限制时允许为空 |

专业风险观察可以随包展示，但不能把技术有效的视频候选标为“审美不通过”。
没有父审核包时 `differences` 必须为空；存在父包时必须完整列出实际变化。每个差异引用的产物都必须出现在 `difference_source` 或本包其他直接输入中。`known_limitations.source_ref` 必须指向 `known_limitation_source` 或 `professional_review_report` 输入。
蓝图、计划、时间线符合性、锚点、渲染、专业审片、锁集和父包由带角色输入唯一绑定。视频审核包始终允许 `request_changes`、`accept_current_video`、`pause` 和 `cancel_branch`；`request_delivery` 是否允许由项目接口在提交决定时检查目标交付版本是否具有 `delivery_profile_id`、`subtitle_mode` 且不存在活动技术阻断，不保存几乎恒定的动作数组。
“粗剪”“精剪”“最终候选”等名称没有跨项目稳定判定标准，也不改变任何消费者行为，因此不进入合同。界面使用版本关系和当前流程阶段说明候选，不保存主观阶段标签。

### 5.4 `review-session`

`review-session` 是项目接口保存的运行记录，不是正式剪辑产物：

| 字段 | 类型 | 必需 |
|---|---|---|
| `player_session_id` | `Uuid` | 是 |
| `review_package_id` | `Uuid` | 是 |
| `opened_at` | `Timestamp` | 是 |
| `closed_at` | `Timestamp` | 条件，会话关闭、超时失效或分支结束后出现 |

会话只证明用户打开了确切审核包；项目、分支和渲染都由该包唯一解析，不在会话中复制。它不证明用户看完或喜欢该视频。
会话仍活动时省略 `closed_at`；播放器会话正常关闭、超时失效或项目分支结束时写入关闭时间，此后记录不可修改。

## 6. 用户审核决定

### 6.1 `review-decision`

写入者：项目接口与状态服务。用户原始文字和附件不得被模型改写后再保存。

输入：

- `review_package -> blueprint-review-package 或 video-review-package [1]`
- `decision_attachment -> stored-file(file_kind=review_attachment) [0..n]`

`data`：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `action` | `ReviewAction` | 是 | 必须属于该审核包类型允许动作；`request_delivery` 还必须通过提交时交付前置检查 |
| `player_session_id` | `Uuid` | 是 | 证明实际打开的播放器会话 |
| `raw_text` | `NonEmptyText` | 条件 | 用户提交文字时出现并保存原文 |
| `accepted_review_item_ids` | `array<Uuid>` | 条件 | 蓝图审核决定实际接受至少一个可判断事项时出现，至少一项 |
| `protected_scope_refs` | `array<ScopeRef>` | 条件 | 用户实际要求保留或接受范围时出现，至少一项 |
| `requested_unlock_scope_refs` | `array<ScopeRef>` | 条件 | 用户明确允许重新打开既有锁时出现，至少一项 |

规则：

- `approve_blueprint_direction` 只有在包中至少存在一个 `representation_level!=missing` 的审核事项时才合法，并必须包含全部此类事项；任何 `missing` 事项不得进入接受范围；
- `request_changes` 可以同时接受未要求修改的可判断审核事项，以形成局部锁；
- 视频审核包产生的决定必须省略 `accepted_review_item_ids`，视频接受范围使用 `protected_scope_refs`；
- `accept_current_video` 表示当前不要求继续创意修改，不自动进入交付；其保护范围必须完整覆盖当前候选时间线；
- `request_delivery` 才能启动交付收尾，并且同样必须完整覆盖当前候选时间线；
- 审核包和附件由直接输入绑定；实际观看渲染由该包和 `player_session_id` 对应的 `review-session` 共同验证，不在决定中复制；
- 用户以后仍可修改已经接受的范围，届时创建新决定和新分支。

“完整覆盖当前候选时间线”指至少一个 `ScopeRef(kind=timeline_range)` 从该审核包时间线首帧覆盖到渲染末帧；多个连续且无空洞范围也允许。
`approve_blueprint_direction` 必须出现 `accepted_review_item_ids`；`accept_current_video` 和 `request_delivery` 必须出现 `protected_scope_refs`。其他动作只有用户确实接受、保护或解锁局部范围时才出现相应字段，不写空数组。
视频审核包的 `request_delivery` 提交时，项目接口必须验证本次目标交付版本均有 `delivery_profile_id` 和 `subtitle_mode`，且分支没有活动技术阻断；失败时不创建决定，而是返回确切缺失规格或阻断记录。

## 7. 原始反馈与原子反馈

### 7.1 `raw-feedback`

写入者：项目接口。

输入：

- `review_decision -> review-decision [1]`
- `raw_audio -> stored-file(file_kind=review_attachment, media_type=audio) [0..1]`，必须同时是输入审核决定的附件

`ReviewMarker`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `marker_id` | `Uuid` | 是 |
| `player_frame` | `integer` | 是，大于等于 0 且严格小于审核包渲染总帧数 |
| `note` | `NonEmptyText` | 条件，用户在该标记上写了说明时出现并保存原文 |

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `user_timecode_texts` | `array<NonEmptyText>` | 条件，用户写了至少一个时间码时出现并保存原始写法 |
| `markers` | `array<ReviewMarker>` | 条件，用户创建了至少一个播放器标记时出现；按 `player_frame` 升序且 `marker_id` 唯一 |

审核决定的 `raw_text`、唯一 `raw_audio` 输入、审核决定中的其他附件、`user_timecode_texts` 或至少一个带 `note` 的标记必须有一项存在。其他用户附件直接从审核决定输入读取，不在此重复登记。唯一审核决定输入的动作必须为 `request_changes`；审核包沿该决定输入解析。
两个集合没有实际内容时省略，不用空数组表示“用户没有提供”。

### 7.2 `AtomicFeedback`

`FeedbackSourceFragment`：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `kind` | 枚举 | 是 | `text`、`audio`、`attachment`、`marker` |
| `text` | `NonEmptyText` | 条件 | 仅 `text` 时出现，必须是用户原文连续片段 |
| `audio_start_ms` | `integer` | 条件 | 仅 `audio` 时出现且大于等于 0 |
| `audio_end_ms_exclusive` | `integer` | 条件 | 仅 `audio` 时出现且大于起点 |
| `attachment_artifact_id` | `Uuid` | 条件 | 仅 `attachment` 时出现 |
| `marker_id` | `Uuid` | 条件 | 仅 `marker` 时出现 |

| 字段 | 类型 | 必需 |
|---|---|---|
| `atomic_feedback_id` | `Uuid` | 是 |
| `source_fragments` | `array<FeedbackSourceFragment>` | 是，至少一项 |
| `observation` | `NonEmptyText` | 是，描述用户感受到什么 |
| `suggested_solution` | `NonEmptyText` | 条件，用户确实提出解决办法时出现 |
| `constraint_strength` | 要求强度枚举 | 是 |
| `depends_on_atomic_feedback_ids` | `array<Uuid>` | 是，指向同一 `feedback-analysis` 中必须先处理的原子反馈，不允许环 |
| `conflicts_with_atomic_feedback_ids` | `array<Uuid>` | 是，指向同一分析中不能同时满足的原子反馈，关系必须双向登记 |

不保存“情绪分”“审美分”或模型生成的重要性总分。
原子反馈的定位候选统一由 `AnchorCandidate` 保存，`AtomicFeedback` 不复制一份含义更弱的范围数组。
`FeedbackSourceFragment.attachment_artifact_id` 必须出现在 `feedback-analysis` 的 `feedback_attachment` 输入中；音频片段范围必须落在输入 `raw-feedback` 的唯一 `raw_audio` 文件时长内；标记必须存在于输入原始反馈。
用户没有提出具体解决办法时省略 `suggested_solution`；模型不得替用户补写后再冒充原始建议。

## 8. 模型反馈分析

### 8.1 `AnchorCandidate`

| 字段 | 类型 | 必需 |
|---|---|---|
| `anchor_candidate_id` | `Uuid` | 是 |
| `atomic_feedback_id` | `Uuid` | 是 |
| `scope_refs` | `array<ScopeRef>` | 条件，`exact`、`contextual`、`ambiguous` 时出现且至少一项；`unresolved` 时省略 |
| `resolution` | 枚举 | 是：`exact`、`contextual`、`ambiguous`、`unresolved` |
| `evidence_refs` | `array<ArtifactFieldRef>` | 是，至少一项，指向当前反馈分析直接输入中的锚点、审核包、原始反馈或附件依据 |
| `explanation` | `NonEmptyText` | 是 |

### 8.2 `RootCauseCandidate`

| 字段 | 类型 | 必需 |
|---|---|---|
| `root_cause_candidate_id` | `Uuid` | 是 |
| `atomic_feedback_id` | `Uuid` | 是 |
| `target_refs` | `array<ArtifactFieldRef>` | 是，至少一项并指向可能需要改变的现有专业决定或确切字段 |
| `explanation` | `NonEmptyText` | 是 |
| `evidence_refs` | `array<ArtifactFieldRef>` | 是，至少一项，指向当前反馈分析直接输入中的审核、时间线或素材证据 |
| `status` | 枚举 | 是：`preferred`、`alternative`、`unresolved` |

创意根因使用 `ArtifactFieldRef.object_type=decision` 指向稳定决定；输入、编译、适配、验证或交付问题指向确切字段。根因候选不保存责任方；影响计算代码按流程合同第 15 节字段所有权登记解析，避免模型自选路由。
同一原子反馈可以有多个 `alternative`；只有证据支持首选时才允许一个 `preferred`。无法区分时所有候选使用 `unresolved`，不得伪造首选。

### 8.3 `feedback-analysis`

写入者：反馈分析模型任务。

输入：

- `raw_feedback -> raw-feedback [1]`
- `review_package -> blueprint-review-package 或 video-review-package [1]`
- `review_anchor_map -> review-anchor-map [1]`
- `evidence_package -> evidence-package [0..1]`
- `feedback_attachment -> stored-file(file_kind=review_attachment) [0..n]`，必须等于本次模型实际读取的审核决定附件子集
- `analysis_context -> 当前审核包直接引用的蓝图、计划、执行、符合性、专业审片或限制来源产物 [1..n]`

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `atomic_feedback` | `array<AtomicFeedback>` | 是，至少一项 |
| `anchor_candidates` | `array<AnchorCandidate>` | 是，至少一项且每条原子反馈至少有一个候选；无法定位时使用 `resolution=unresolved` 并省略范围 |
| `root_cause_candidates` | `array<RootCauseCandidate>` | 是，只有 `clarification_required=true` 且当前证据无法提出任何可回链候选时才允许为空 |
| `clarification_required` | `boolean` | 是 |
| `clarification_reason` | `NonEmptyText` | 条件，仅 `clarification_required=true` 时出现 |

模型不得在此对象中直接写失效产物、返回状态或解锁结果。
只有锚点和根因均无法通过现有版本、并列候选或比较分支诚实表达时，`clarification_required` 才能为 `true`。
`clarification_required=false` 时省略 `clarification_reason`；为 `true` 时必须出现。所有锚点和根因候选必须指向本对象中的原子反馈。
所有根因候选的决定和字段必须解析到 `analysis_context`、`review_package`、`review_anchor_map`、`evidence_package` 或 `feedback_attachment` 输入，不能引用模型没有实际读取的历史产物。
`clarification_required=false` 时，每条原子反馈必须至少有一个非 `unresolved` 锚点候选和一个 `preferred` 根因候选，或具有两个以上可进入比较分支的 `alternative` 根因候选；`true` 时允许某条原子反馈没有可执行根因，但不得伪造占位引用。

## 9. 代码影响计算

### 9.1 字段所有权

影响计算服务使用流程合同第 15 节登记表，把每个 `decision_id` 和可变更产物字段映射到唯一 `ResponsibilityOwner`。`ArtifactFieldRef` 必须通过 `artifact_id + object_type + object_key + json_pointer` 唯一解析；映射不存在、对象键失效或出现多个所有者时必须验证失败，不能由模型临时选择。

### 9.2 `dependency-graph-snapshot`

写入者：项目状态与依赖服务代码。

输入：`graph_source -> 当前分支中参与本轮影响计算的正式产物 [1..n]`。每个根产物、决定拥有产物、锁来源和审核决定都必须包含在输入中。

`DependencyEdge`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `edge_id` | `Uuid` | 是 |
| `from_ref` | `ArtifactFieldRef` | 是 |
| `to_ref` | `ArtifactFieldRef` | 是 |
| `reason` | 枚举 | 是：`input_dependency`、`decision_dependency`、`time_propagation`、`capability_binding`、`approval_coverage` |

`dependency-graph-snapshot.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `source_state_revision` | `integer` | 是，等于生成时项目分支状态修订 |
| `edges` | `array<DependencyEdge>` | 是，`edge_id` 唯一；没有跨字段依赖时允许为空 |

每条边的两端都必须解析到 `graph_source` 直接输入。没有依赖边的根因字段不需要为了“完整图”再复制成节点；影响计算直接从根因候选的 `target_refs` 开始。字段所有者和决定标识均由 `ArtifactFieldRef` 与流程合同登记表解析，不在图中复制。
决定依赖不允许环；时间传播边必须从较早或同位置字段指向受其位置影响的字段。快照只服务绑定的状态修订，状态或输入变化后必须重新生成。

### 9.3 `AcceptanceCriterion`

| 字段 | 类型 | 必需 |
|---|---|---|
| `criterion_id` | `Uuid` | 是 |
| `atomic_feedback_id` | `Uuid` | 是 |
| `kind` | 枚举 | 是：`technical_assertion`、`semantic_requirement`、`user_observable` |
| `statement` | `NonEmptyText` | 是 |
| `scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `registered_check_id` | `NonEmptyText` | 条件，仅 `kind=technical_assertion` 时出现 |

验证责任由 `kind` 固定映射：`technical_assertion -> code`、`semantic_requirement -> professional_review`、`user_observable -> user`，不重复保存责任枚举。技术断言必须出现登记检查编号，另外两类必须省略；只有该检查通过时系统才能自动宣布技术条件满足，其他条件保留为专业观察或用户判断。

### 9.4 `feedback-impact`

写入者：影响计算服务代码。

输入：

- `feedback_analysis -> feedback-analysis [1]`
- `review_package -> blueprint-review-package 或 video-review-package [1]`
- `dependency_graph -> dependency-graph-snapshot [1]`
- `lock_set -> lock-set [1]`

只有 `feedback-analysis.clarification_required=false` 时才允许生成本产物。每条原子反馈必须已有一个可执行首选根因，或明确进入比较分支；仍需用户澄清的分析先回到用户，不得创建空影响结果。

`ReplanTargetSeed`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `replan_target_id` | `Uuid` | 是 |
| `target_refs` | `array<ArtifactFieldRef>` | 是，至少一项并指向同一最早产物中需要改变的决定或确切字段 |

全部引用必须具有同一 `artifact_id`，并按字段所有权登记解析到同一责任方；该产物和责任方就是种子的重规划目标，不另存可从引用推导的产物标识或责任枚举。不同原子反馈若属于互不依赖的根因链，可以产生多个种子；同一责任方和目标产物的相交种子应合并。

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `selected_root_cause_candidate_ids` | `array<Uuid>` | 是，至少一项；每个进入计算的原子反馈至少选择一个 |
| `replan_targets` | `array<ReplanTargetSeed>` | 是，至少一项且 `replan_target_id` 唯一 |
| `direct_invalidated_refs` | `array<ArtifactFieldRef>` | 是，至少一项 |
| `propagated_invalidated_refs` | `array<ArtifactFieldRef>` | 条件，依赖传播产生至少一项额外失效时出现，至少一项 |
| `applied_dependency_edge_ids` | `array<Uuid>` | 条件，实际应用至少一条输入依赖图边时出现，至少一项 |
| `preserved_scope_refs` | `array<ScopeRef>` | 条件，本轮存在需要显式保护的未失效范围时出现，至少一项 |
| `conflicting_lock_ids` | `array<Uuid>` | 条件，至少一个活动锁与失效范围相交时出现，至少一项且只能引用输入锁集 |
| `required_unlock_scope_refs` | `array<ScopeRef>` | 条件，完成修改确实需要解锁至少一个范围时出现，至少一项 |
| `invalidated_review_decision_ids` | `array<Uuid>` | 条件，至少一个接受决定被实际变化覆盖时出现，至少一项 |
| `acceptance_criteria` | `array<AcceptanceCriterion>` | 是，至少一项且每条原子反馈至少对应一项 |
| `comparison_replan_target_ids` | `array<Uuid>` | 条件，需要至少一个并列比较分支时出现，至少一项且只能指向本对象重规划种子 |

直接失效和传播失效不能由模型自由生成，必须能够由选中根因、重规划种子和 `applied_dependency_edge_ids` 重算。依赖图由唯一直接输入绑定，不在 `data` 复制其产物标识。
条件集合省略表示影响计算已经完成且对应事实不存在，不表示尚未计算；是否完成由正式产物存在和通过的验证记录证明。

### 9.5 影响计算算法

1. 验证原始反馈、审核包、渲染和锚点映射属于同一观看版本；
2. 验证所有锚点候选引用存在；
3. 为每条原子反馈选择可定位的根因候选；实质差异无法消歧时保留比较分支或请求用户澄清；
4. 按互不依赖的根因链生成一个或多个 `ReplanTargetSeed`，并读取每个目标字段的唯一所有者；
5. 将各种子决定拥有字段和明确修改字段加入直接失效集合；
6. 沿输入依赖、决定依赖、时间传播和能力绑定边计算传递闭包；
7. 与活动锁求交，产生锁冲突；
8. 只在依赖无法继续成立时提出必要解锁；
9. 计算哪些审核事项和用户接受决定被覆盖；
10. 由代码比较父版与候选版，把每项真实差异分类为 `content_bearing`、`delivery_only` 或 `undetermined`；
11. 根据失效的用户决定和差异分类计算审核返回目标。

“最小”表示不重建无依赖关系的范围；“充分”表示根因和所有依赖下游都被覆盖。两者由图计算，不由自然语言字段声明。
任何无法解析的字段、未知操作参数、缺少父版或缺少时间线差异证据都会产生 `undetermined`，不能为了绕过用户审核而归入 `delivery_only`。

## 10. 锁

### 10.1 `Lock`

| 字段 | 类型 | 必需 |
|---|---|---|
| `lock_id` | `Uuid` | 是 |
| `lock_type` | 枚举 | 是：`user_accepted`、`user_protected`、`hard_constraint`、`dependency_stable`、`temporary_production` |
| `scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `source_review_decision_id` | `Uuid` | 条件，仅 `user_accepted` 或 `user_protected` 时出现 |
| `source_requirement_id` | `Uuid` | 条件，仅 `hard_constraint` 时出现 |
| `reason` | `NonEmptyText` | 是 |

`user_accepted` 和 `user_protected` 必须只出现审核决定来源；`hard_constraint` 必须只出现要求来源；`dependency_stable` 和 `temporary_production` 必须省略两个来源字段。两个来源字段不能同时出现。

### 10.2 `lock-set`

写入者：状态与审核服务。

输入：

- `review_decision -> review-decision [0..1]`
- `predecessor_lock_set -> lock-set [0..1]`
- `feedback_impact -> feedback-impact [0..1]`

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `active_locks` | `array<Lock>` | 是，`lock_id` 唯一 |

首次空锁集允许三个输入均为空。其他版本必须至少有前版本锁集，并由审核决定或反馈影响解释新增、保留和移除。移除项由前后 `active_locks` 集合差确定，不保存可重算的 `removed_lock_ids`；每项移除仍必须在同一版本的反馈影响或用户解锁范围中有依据。

### 10.3 解锁

允许解锁原因：

- 用户明确要求；
- 上游业务目标改变；
- 依赖图证明结构变化不可避免；
- 旧锁依赖错误素材事实；
- 媒体或能力替换使旧决定无法实现。

不得为方便重新生成而全部解锁。

## 11. 重规划与返回路线

### 11.1 `replan-request`

写入者：影响计算服务。

输入：`feedback_impact -> feedback-impact [1]`。

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `replan_target_id` | `Uuid` | 是，指向输入影响记录中的一个 `ReplanTargetSeed` |
| `allowed_change_scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `must_preserve_scope_refs` | `array<ScopeRef>` | 条件，本请求存在至少一个必须显式保留的范围时出现，至少一项 |
| `requirement_ids` | `array<Uuid>` | 条件，本次修改受至少一条当前要求约束时出现，至少一项 |
| `acceptance_criterion_ids` | `array<Uuid>` | 是，至少一项并指向输入影响记录中适用于本请求的验收条件 |
| `comparison_branch_id` | `Uuid` | 条件，仅本请求需要比较分支时出现 |

被调用责任方只能修改允许范围，不能借机重做全项目。
目标责任方、目标产物、决定和字段均由 `replan_target_id` 指向的种子唯一解析，不在请求中复制。每个重规划种子必须恰好生成一个 `replan-request`。
只有 `replan_target_id` 出现在输入影响记录 `comparison_replan_target_ids` 中时才出现 `comparison_branch_id`，并必须指向为本请求创建的比较分支；其他请求省略。需要替代的产物集合由输入影响记录的失效引用和审核返回路线确定，不在任务投影中复制。

### 11.2 `review-return-route`

写入者：影响计算服务代码。

输入：

- `feedback_impact -> feedback-impact [1]`
- `replan_request -> replan-request [1..n]`

`RebuildTarget`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `invalidated_refs` | `array<ArtifactFieldRef>` | 是，至少一项且全部属于同一需要被替代的现有产物 |

`data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `rebuild_targets` | `array<RebuildTarget>` | 是，至少一项 |
| `return_target` | `ReviewReturnTarget` | 是 |

返回规则：

| 实际失效 | 返回目标 |
|---|---|
| 蓝图审核事项或蓝图方向接受决定失效 | `blueprint_review` |
| 蓝图方向仍有效，但存在未被有效用户决定覆盖的 `content_bearing` 或 `undetermined` 变化 | `video_review` |
| 全部变化均为 `delivery_only` | `delivery_qc` |

同轮存在多类变化时按 `blueprint_review > video_review > delivery_qc` 取覆盖范围最广的单一返回目标；该优先级只决定审核载体，不改变各重规划请求的责任方。
每个 `RebuildTarget` 的源产物标识由其 `invalidated_refs[*].artifact_id` 唯一取得，同一源产物只能出现一个重建目标；直接、传播或审核覆盖原因由这些引用在输入 `feedback-impact` 中所属集合确定。最早责任方集合从输入重规划请求对应的种子计算，失效审核决定从输入影响记录读取；路线不复制源产物标识、原因、责任方或审核决定集合。每个重建目标创建与该源产物同类型的新版本，责任方按源字段所有权登记解析。

专业风险审片不是返回目标；它是生成视频审核包前的内部观察步骤。

## 12. 回归与完成判断

每轮修改后，代码验证：

- 新产物引用的父版本正确；
- 直接和传播失效范围已经重建；
- 保留锁没有被修改；
- 必要解锁有依据；
- 未触及范围没有执行差异；
- 时间变化已经传播到后续定位；
- 蓝图、执行计划、时间线、渲染和审核包属于同一版本链；
- 适用技术检查没有新增失败。

专业审片可以判断：

- 用户描述的现象是否仍可能存在；
- 修改是否产生新的注意力、连续性或表达风险；
- 是否有更早根因仍未处理。

用户判断：

- 修改后的观看效果是否满足自己的要求；
- 是否继续修改；
- 是否接受当前视频；
- 是否明确要求交付。

代码不得自动宣布 `semantic_requirement` 或 `user_observable` 已经审美满足。

## 13. 正式类型登记

本合同新增或定义的正式 `artifact_type`：

- `review-anchor-map`
- `blueprint-review-package`
- `video-review-package`
- `review-decision`
- `raw-feedback`
- `feedback-analysis`
- `dependency-graph-snapshot`
- `feedback-impact`
- `lock-set`
- `replan-request`
- `review-return-route`

`AcceptanceCriterion` 只作为严格元素嵌入影响记录；重规划请求通过稳定条件标识引用，不复制完整对象。所有版本均由正式产物身份和前版本引用表达。
