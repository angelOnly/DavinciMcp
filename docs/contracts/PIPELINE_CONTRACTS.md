---
状态: 草案
规范版本: 0.5.0
最后更新: 2026-07-29
主要读者: 接口、状态、编排、模型运行器、编译器、适配器与测试实现者
运行时直接读取: 是，未来由结构验证器使用等价 JSON Schema
适用流程: 所有正式产物、运行记录、状态记录与组件交接
---

# 剪辑流程与数据合同

> 本文是完整目标系统的合同草案，不是当前实现清单。`schemas/` 仍为空；实施时按纵向切片逐个验证和落地 Schema，不因本文已经设计字段就一次性全部生成。

## 1. 文档职责

本文是运行字段的唯一规范来源，定义：

- 公共数据类型；
- 正式产物的最小外层；
- 项目状态、任务、生产运行、验证和阻断记录；
- 每类流程产物的字段、类型、写入者和消费者；
- 数组元素、枚举、引用、时间范围和失效规则。

产品、流程、架构和专家方法文档不得重复定义不完整字段。进入实现后，`schemas/` 中的 JSON Schema 必须逐项由本文生成或与本文同步。

反馈、审核、锁和影响范围的专用对象见 [用户反馈、版本与影响范围合同](FEEDBACK_VERSION_CONTRACT.md)。技术验证和专业风险审片的检查规则见 [验证与证据合同](../quality/QA_EVIDENCE_CONTRACT.md)。

所有字段还必须通过 [视频剪辑产品最小字段设计原则](FIELD_DESIGN_PRINCIPLES.md) 的准入审查。本文若保留了无法说明真实消费者、不能解释省略语义或可由权威输入低成本重建的字段，视为合同缺陷，不得直接转成 Schema。

## 2. 字段设计规则

### 2.1 字段存活条件

一个字段必须先满足下列至少一项：

- 被明确下游组件读取；
- 用于技术验证；
- 用于版本、血缘、反馈或审计；
- 用于向用户展示不可从其他字段可靠推导的信息。

并且必须同时明确唯一写入者、真实消费者、消费动作、类型、单位、出现条件和省略语义。没有消费者、只用于重复展示、可由权威输入低成本确定性得到或长期为空的字段删除，不以“以后可能有用”为理由保留。

### 2.2 严格结构

- 所有正式对象默认 `additionalProperties: false`。
- 不允许没有元素类型的数组。
- 不允许没有键格式和值结构的 Map。
- 动态集合优先使用带稳定标识符的对象数组。
- 标识符数组默认不得包含重复项；只有字段合同明确声明时，数组顺序才表达业务顺序。
- 条件字段只在条件成立时出现；条件不成立时省略，不能写 `null`、空字符串或占位对象。
- `null` 只允许表达“该事实经过尝试仍未知，并且消费者必须区分未知与未提供”；字段表必须明确说明该语义。
- “字段省略”和“字段值为 `null`”不得混用表达同一事实。
- 枚举外值必须验证失败，不能由模型临时发明。
- 时间范围统一使用左闭右开区间。
- 任何自然语言字段都不能替代稳定标识、范围或枚举。

### 2.3 内容与状态分离

正式产物不可变，因此下列内容不进入所有产物的公共外层：

| 原公共字段 | 新归属 | 原因 |
|---|---|---|
| `artifact_revision` | 由 `predecessor_artifact_id` 和版本图生成显示序号 | 避免分支时递增语义不清 |
| `workflow_version` | `producer-run` | 同一次运行统一记录 |
| `producer`、`producer_revision` | `producer-run` | 避免每个产物重复 |
| `model_revision` | `producer-run` | 只对模型运行适用 |
| `status` | `validation-record`、`task-run` 或 `blocker` | 产物内容与生命周期分离 |
| `parent_artifact_ids` | 带角色的 `inputs` 和单一前版本引用 | 明确每个输入用途 |
| `input_fingerprints` | 输入产物和生产运行记录 | 不维护自由键 Map |
| 顶层 `evidence_refs` | 具体事实、解释或决定 | 必须知道证据支持哪项结论 |
| 顶层 `warnings` | 专用风险观察或类型化问题 | 不设置万能警告数组 |
| 未定义 `payload` | 按 `artifact_type` 选择的严格 `data` 结构 | 禁止空对象充当合同 |

这里的“状态分离”不禁止技术报告保存其领域事实。例如预检报告可以保存某次完整解码检查的 `pass` 或 `fail`，时间线符合性报告可以保存计划差异。`validation-record` 保存的是“这个正式产物本身是否满足指定合同”的验证结论；两者不得混为一个字段，也不得用领域报告结果代替结构验证。

### 2.4 字段表阅读规则

本文字段表统一使用以下语义：

- “必需=是”：每个合法成功对象都必须出现；
- “必需=条件”：只在该行或紧随表格的规则明确成立时出现；条件不成立时字段必须省略；
- “允许为空”的数组：表示生产者已经完成该项检查或规划但结果集合确实为空，不表示尚未处理；
- 每个正式产物章节的“写入者”是该产物全部 `data` 字段的唯一写入组件；嵌入 `DecisionRecord` 的专业决定责任按第 15 节覆盖；
- 字段表负责类型、基数、出现条件和局部约束；第 15.4 节“字段消费者登记”负责统一登记唯一写入者、直接消费者、消费动作和删除后的可观察失败。两处必须同时成立。
- 只被结构验证器读取的字段必须服务明确检查，不能以“可校验”为由保存重复事实。

正式产物外层 `inputs` 是下游解析权威事实的入口。某个标识已经能由唯一输入角色确定时，`data` 不再复制同一标识。

### 2.5 数组与业务顺序

- 字段表写“至少一项”时，空数组验证失败。
- 字段表写“允许为空”时，空数组只表示生产者已经完整执行该职责且确认没有对应结果；不得表示任务尚未运行。
- 条件数组只有实际存在至少一项时才出现；条件不成立时省略，不写空数组。
- 表示用户顺序、影片顺序、调用顺序或时间顺序的数组必须在字段表中明确写出排序规则；其他数组顺序没有业务含义，比较时按稳定键处理。
- 若消费者无需区分“完整检查后没有结果”和“不适用”，优先使用条件数组；只有消费者确实需要完整集合语义时才保留必需空数组。

## 3. 公共数据类型

### 3.1 标量

| 类型名 | JSON 类型 | 约束 |
|---|---|---|
| `Uuid` | `string` | RFC 4122/9562 规范形式的小写 UUID；写入前规范化，存储与比较均使用规范化值 |
| `Timestamp` | `string` | RFC 3339 UTC，必须含 `Z` |
| `SemVer` | `string` | `主版本.次版本.修订版本` |
| `Sha256` | `string` | 64 位小写十六进制 |
| `JsonPointer` | `string` | RFC 6901；空字符串表示整个对象 |
| `NonEmptyText` | `string` | 去除首尾空白后长度大于 0 |
| `StableObjectKey` | `string` | 按第 15 节登记键字段规范化后的非空字符串；UUID 使用小写标准形式，整数使用无前导零十进制 |
| `LanguageTag` | `string` | 规范化 BCP 47 语言标签，例如 `zh-CN`；不能保存“中文之类”的自由描述 |
| `RegisteredSpecId` | `string` | 来自版本化技术规格登记表的稳定非空标识；容器、编码、色彩空间和伽马使用，不能由模型临时发明 |

### 3.2 `FrameRate`

| 字段 | 类型 | 必需 | 约束与消费者 |
|---|---|---|---|
| `numerator` | `integer` | 是 | 大于 0；编译器和时间线验证使用 |
| `denominator` | `integer` | 是 | 大于 0；帧率为两者之比 |

不得用浮点 `29.97` 代替 `30000/1001`。

### 3.3 `SourceTimeRange`

源媒体范围以媒体时间基准中的整数 tick 表示：

| 字段 | 类型 | 必需 | 约束与消费者 |
|---|---|---|---|
| `media_revision_id` | `Uuid` | 是 | 全局唯一的不可变物理文件修订；证据、编译和失效计算使用，逻辑素材由项目输入中的唯一映射解析 |
| `time_base_numerator` | `integer` | 是 | 大于 0；每 tick 秒数的分子 |
| `time_base_denominator` | `integer` | 是 | 大于 0；每 tick 秒数的分母 |
| `start_tick` | `integer` | 是 | 大于等于 0，包含 |
| `end_tick_exclusive` | `integer` | 是 | 大于 `start_tick`，不包含 |

`SourceTimeRange` 不允许引用“最新版媒体”；必须绑定确切 `media_revision_id`。

### 3.4 `AssetRevisionRef` 与 `SourceLocator`

`AssetRevisionRef` 用于没有源时间轴的图片和文档：

| 字段 | 类型 | 必需 |
|---|---|---|
| `media_revision_id` | `Uuid` | 是 |

`SourceLocator` 是带标签联合类型：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `kind` | 枚举 | 是 | `timed_range`、`static_asset`；结构验证器选择对应变体 |
| `timed_range` | `SourceTimeRange` | 条件 | 仅 `kind=timed_range` 时出现；证据访问、规划和编译定位有时间轴媒体 |
| `static_asset` | `AssetRevisionRef` | 条件 | 仅 `kind=static_asset` 时出现；证据访问和规划定位图片或无时间轴文档 |

两个定位字段必须且只能出现一个。视频和音频必须使用 `timed_range`；图片和无时间轴文档必须使用 `static_asset`。

### 3.5 `FrameInterval`

`FrameInterval` 只表示已经由外层对象绑定坐标系后的局部帧区间：

| 字段 | 类型 | 必需 | 约束 |
|---|---|---|---|
| `start_frame` | `integer` | 是 | 大于等于 0，包含 |
| `end_frame_exclusive` | `integer` | 是 | 大于 `start_frame`，不包含 |

### 3.6 `TimelineFrameRange`

| 字段 | 类型 | 必需 | 约束与消费者 |
|---|---|---|---|
| `timeline_id` | `Uuid` | 是 | 逻辑时间线 |
| `timeline_revision_id` | `Uuid` | 是 | 不可变时间线版本 |
| `frame_rate` | `FrameRate` | 是 | 目标时间线帧率 |
| `frame_interval` | `FrameInterval` | 是 | 在该时间线修订内定位 |
| `drop_frame` | `boolean` | 是 | 只影响时间码显示与映射，不改变帧索引 |

`TimelineFrameRange` 只能引用已经由 Resolve 创建并登记的真实时间线修订，不能用于蓝图中尚未执行的目标位置。

### 3.7 `OutputFrameRange`

蓝图尚未执行时使用目标交付版本坐标：

| 字段 | 类型 | 必需 | 约束与消费者 |
|---|---|---|---|
| `deliverable_id` | `Uuid` | 是 | 必须存在于当前 `project-intake`；蓝图编译器使用 |
| `frame_rate` | `FrameRate` | 是 | 必须与目标交付版本一致 |
| `frame_interval` | `FrameInterval` | 是 | 在目标交付版本坐标中定位 |

### 3.8 公共枚举

`TrackRole` 只允许：

`video_primary`、`video_secondary`、`video_overlay`、`graphics`、`dialogue`、`voiceover`、`natural_sound`、`ambience`、`music`、`sound_effect`、`subtitle`、`title`。

`DecisionDomain` 只允许：

`content`、`audio`、`visual`、`typography`、`blueprint`、`preview`、`finishing`。

`ResponsibilityOwner` 用于任务、阻断和反馈路由，只允许：

`user`、`project_intake`、`media_evidence`、`source_understanding`、`content`、`audio`、`visual`、`typography`、`blueprint`、`preview`、`capability`、`compiler`、`davinci_adapter`、`environment_operator`、`technical_validation`、`professional_review`、`finishing`、`delivery_packaging`、`review_feedback`。

`ReviewReturnTarget` 只允许：

`blueprint_review`、`video_review`、`delivery_qc`。

`RepresentationLevel` 只允许：

`production`、`representative`、`structural`、`missing`。

### 3.9 `ArtifactInputRef`

| 字段 | 类型 | 必需 | 约束 |
|---|---|---|---|
| `role` | `string` | 是 | 必须属于目标 `artifact_type` 章节登记的输入角色 |
| `artifact_id` | `Uuid` | 是 | 必须存在且属于同一项目；跨分支输入需由合同明确允许 |

每个产物章节使用 `角色 -> artifact_type [基数]` 登记输入。例如 `[1]` 表示恰好一项，`[0..1]` 表示零或一项，`[1..n]` 表示至少一项。同一角色是否允许多项由该登记决定，数组顺序不表达优先级。未登记角色或类型组合必须验证失败。

### 3.10 `ArtifactFieldRef`

| 字段 | 类型 | 必需 |
|---|---|---|
| `artifact_id` | `Uuid` | 是 |
| `object_type` | 登记嵌套对象类型 | 条件，仅引用登记嵌套对象时出现 |
| `object_key` | `StableObjectKey` | 条件，与 `object_type` 同时出现并指向该类型的唯一对象 |
| `json_pointer` | `JsonPointer` | 是，`object_key` 出现时相对该嵌套对象，否则相对产物 `data` 根 |

用于指向一个正式产物中的确切字段。解析顺序固定为：

1. 用 `artifact_id` 取得不可变正式产物；
2. 若 `object_type` 和 `object_key` 出现，按第 15 节登记的“产物类型 + 嵌套对象类型 + 键字段”取得唯一对象；
3. 从该对象或 `data` 根应用 `json_pointer`。

禁止用可变数组下标代替已有稳定对象标识。`object_type` 可以区分同一业务 UUID 在不同对象数组中的合法复用，例如同一个 `content_block_id` 同时出现在内容块和文字剪辑块中。引用无法唯一解析、对象类型未登记或仍使用动态数组下标时必须验证失败。

### 3.11 `ScopeRef`

`ScopeRef` 是带标签的联合类型：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `kind` | 枚举 | 是 | `whole_project`、`source_locator`、`output_range`、`timeline_range`、`artifact_field`、`review_item` |
| `source_locator` | `SourceLocator` | 条件 | 仅 `kind=source_locator` 时出现 |
| `output_range` | `OutputFrameRange` | 条件 | 仅 `kind=output_range` 时出现 |
| `timeline_range` | `TimelineFrameRange` | 条件 | 仅 `kind=timeline_range` 时出现 |
| `artifact_field` | `ArtifactFieldRef` | 条件 | 仅 `kind=artifact_field` 时出现 |
| `review_item_id` | `Uuid` | 条件 | 仅 `kind=review_item` 时出现 |

`whole_project` 时不出现任何定位字段；其他类型必须且只能出现合同指定的一项定位字段。

### 3.12 `EvidenceRef`

`EvidenceRef` 只表示 `evidence-package` 内的素材与项目输入证据，不承载时间线、渲染、工具日志或验证证据。后四类事实使用 `ArtifactFieldRef` 指向对应正式输入或 `stored-file`。

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `evidence_ref_id` | `Uuid` | 是 | 证据包内唯一 |
| `kind` | 枚举 | 是 | `source_media`、`transcript`、`frame`、`measurement`、`user_requirement` |
| `source_locator` | `SourceLocator` | 条件 | `source_media`、`transcript`、`frame`、`measurement` 时出现；转写和测量必须为 `timed_range` |
| `requirement_id` | `Uuid` | 条件 | 仅 `user_requirement` 时出现，指向输入快照要求 |
| `resource_artifact_id` | `Uuid` | 条件 | `transcript`、`frame`、`measurement` 时出现并指向类型匹配的 `stored-file` |
| `producer_run_id` | `Uuid` | 是 | 回链生成证据的运行 |
| `content_sha256` | `Sha256` | 是 | 验证证据内容未变化 |

每种 `kind` 只能出现对应定位字段，其他定位字段必须省略。所有名为 `evidence_ref_ids` 的字段只能引用当前对象所属 `evidence-package`，或当前产物某个直接 `evidence-package` 输入角色中的 `EvidenceRef`；字段合同必须说明使用哪个角色，同一字段不允许隐式混用多个证据包。若需要引用渲染、真实时间线、日志、测量文件或其他正式产物，字段类型必须明确写为 `ArtifactFieldRef`。

各证据类型的字段组合固定如下：

| `kind` | 必须出现 | 必须省略 | `content_sha256` 的规范来源 |
|---|---|---|---|
| `source_media` | `source_locator` | `requirement_id`、`resource_artifact_id` | 对应物理文件修订的完整内容指纹 |
| `transcript`、`frame`、`measurement` | `source_locator`、`resource_artifact_id` | `requirement_id` | 所引 `stored-file.content_sha256` |
| `user_requirement` | `requirement_id` | `source_locator`、`resource_artifact_id` | 对规范化 `Requirement` 对象计算的指纹 |

### 3.13 `DecisionAlternative`

| 字段 | 类型 | 必需 |
|---|---|---|
| `alternative_id` | `Uuid` | 是 |
| `description` | `NonEmptyText` | 是 |
| `not_selected_reason` | `NonEmptyText` | 条件，已经形成当前选择时出现；尚待选择的冲突候选省略 |

嵌入已经形成当前选择的 `DecisionRecord.alternatives` 时，每个备选都未被选择，因此必须出现 `not_selected_reason`。嵌入尚待选择的 `planning-conflict.candidate_resolutions` 时不得出现；用户新定义且被选择的方案也不得出现。

### 3.14 `DecisionRecord`

所有会影响蓝图、制作或反馈路由的专业决定都必须使用：

| 字段 | 类型 | 必需 | 消费者 |
|---|---|---|---|
| `decision_id` | `Uuid` | 是 | 反馈、依赖和审核服务 |
| `domain` | `DecisionDomain` | 是 | 字段所有权和反馈路由使用 |
| `statement` | `NonEmptyText` | 是 | 人类审阅、下游模型 |
| `rationale` | `NonEmptyText` | 是 | 审计和专业风险审片 |
| `scope_refs` | `array<ScopeRef>` | 是 | 至少一项；影响计算 |
| `evidence_ref_ids` | `array<Uuid>` | 是 | 可以为空的仅限纯用户偏好决定；其他至少一项 |
| `requirement_ids` | `array<Uuid>` | 是 | 没有关联要求时为空 |
| `depends_on_decision_ids` | `array<Uuid>` | 是 | 显式决定依赖；不允许环 |
| `uncertainty` | 枚举 | 是 | `supported`、`ambiguous`；证据不足是否阻断只由独立 `evidence-gap-request` 与阻断记录表达 |
| `alternatives` | `array<DecisionAlternative>` | 是 | 无实质备选时为空 |

`uncertainty=supported` 只表示现有证据支持当前选择，不表示客观真理或审美正确。

## 4. 正式产物外层

每个正式产物只允许以下公共字段：

| 字段 | 类型 | 必需 | 写入者与用途 |
|---|---|---|---|
| `artifact_id` | `Uuid` | 是 | 产物存储分配，永不复用 |
| `artifact_type` | 登记枚举 | 是 | 选择本文件中的确切 `data` 合同 |
| `schema_version` | `SemVer` | 是 | 结构验证器选择结构版本 |
| `project_id` | `Uuid` | 是 | 项目隔离 |
| `branch_id` | `Uuid` | 是 | 版本分支隔离 |
| `created_at` | `Timestamp` | 是 | 产物创建时间 |
| `producer_run_id` | `Uuid` | 是 | 回链生产者、模型、工作流和日志 |
| `predecessor_artifact_id` | `Uuid` | 条件 | 存在同类型直接前版本时出现；首次产物省略 |
| `inputs` | `array<ArtifactInputRef>` | 是 | 带角色的正式输入，允许为空 |
| `data` | 按 `artifact_type` 选择的对象 | 是 | 不允许空合同或未知字段 |

同一产物创建后不得修改。验证结果、阻断、用户批准和“当前版本”都由其他记录表达。

### 4.1 `stored-file`

`stored-file` 是保存二进制或文本运行资源的正式产物。它不允许用未定义 JSON 载荷绕过其他业务合同。

允许的 `file_kind`：

`proxy_media`、`transcript`、`frame_image`、`measurement_data`、`tool_log`、`timeline_snapshot`、`render`、`review_attachment`、`validation_evidence`、`capability_resource`、`capability_parameter_set`、`delivery_file`。

`stored-file.data`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `file_kind` | 上述枚举 | 是 | 输入角色按此字段限制用途 |
| `storage_object_id` | `Uuid` | 是 | 存储服务解析为只读本地对象 |
| `media_type` | 枚举 | 是 | `video`、`audio`、`image`、`document`、`json`、`text`、`binary` |
| `mime_type` | `NonEmptyText` | 是 | 播放器、解析器和下载服务使用 |
| `byte_length` | `integer` | 是 | 大于等于 0 |
| `content_sha256` | `Sha256` | 是 | 缓存、审核绑定和审计使用 |
| `display_filename` | `NonEmptyText` | 条件 | 用户提供或发布流程要求显示名时出现；界面和下载使用，不作为身份 |

约束：

- `render` 必须为 `media_type=video`；
- `frame_image` 必须为 `media_type=image`；
- `transcript` 必须为 `json` 或 `text`；
- `measurement_data`、`timeline_snapshot` 和 `capability_parameter_set` 必须为 `json`；
- `tool_log` 和 `validation_evidence` 必须为 `json`、`text` 或 `binary`；
- `delivery_file` 的媒体类型由目标交付版本决定。

## 5. 运行与状态记录

### 5.1 `producer-run`

| 字段 | 类型 | 必需 |
|---|---|---|
| `producer_run_id` | `Uuid` | 是 |
| `project_id` | `Uuid` | 是 |
| `branch_id` | `Uuid` | 是 |
| `producer_kind` | 枚举 | 是：`service`、`model_task`、`compiler`、`adapter`、`validator`、`reviewer` |
| `producer_name` | `NonEmptyText` | 是，必须是登记责任方名称 |
| `responsibility_owner` | `ResponsibilityOwner` | 是，必须与生产者登记表一致；用于动态写入类型和运行文件的字段所有权 |
| `producer_revision` | `NonEmptyText` | 是，Git 提交或构建标识 |
| `model_name` | `NonEmptyText` | 条件，仅 `model_task` 和 `reviewer` 出现 |
| `model_revision` | `NonEmptyText` | 条件，仅 `model_task` 和 `reviewer` 出现 |
| `workflow_version` | `SemVer` | 是 |
| `input_artifact_ids` | `array<Uuid>` | 是，生产运行实际读取的全部正式产物 |
| `started_at` | `Timestamp` | 是 |
| `finished_at` | `Timestamp` | 条件，进入终态时出现 |
| `status` | 枚举 | 是：`running`、`completed`、`failed`、`cancelled` |
| `raw_log_artifact_id` | `Uuid` | 条件，运行确实生成原始日志时出现并指向 `stored-file(file_kind=tool_log)` |

消费者：审计、复现、验证和技能批准。模型字段不再重复写入每个产物。

条件规则：

- `running` 时省略 `finished_at`；终态 `completed`、`failed`、`cancelled` 时必须出现；
- 只有 `producer_kind=model_task` 或 `reviewer` 时两个模型字段出现，其他类型必须省略；
- `input_artifact_ids` 必须与该运行创建产物外层 `inputs` 的并集一致。

`producer-run.input_artifact_ids` 保留的消费者是运行审计与失败复现：生产运行可能在创建任何正式产物前失败，因此不能只从成功产物 `inputs` 反推。成功运行时验证器仍要求两者一致，防止记录未实际读取的输入。

### 5.2 `validation-record`

`ValidationCheck`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `check_id` | `NonEmptyText` | 是，必须来自验证合同登记表 |
| `result` | 枚举 | 是：`pass`、`fail`、`not_applicable` |
| `message` | `NonEmptyText` | 是 |
| `evidence_refs` | `array<ArtifactFieldRef>` | 是，指向验证运行直接输入的正式产物或原始验证文件 |

`validation-record`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `validation_id` | `Uuid` | 是 |
| `subject_artifact_id` | `Uuid` | 是 |
| `validator_run_id` | `Uuid` | 是 |
| `contract_id` | `NonEmptyText` | 是 |
| `contract_version` | `SemVer` | 是 |
| `result` | 枚举 | 是：`pass`、`fail` |
| `checks` | `array<ValidationCheck>` | 是，至少一项 |
| `created_at` | `Timestamp` | 是 |

只有检查选择覆盖合同登记的全部必需检查，且所有适用检查为 `pass`，总结果才可为 `pass`。`not_applicable` 必须符合检查目录的适用条件并在 `message` 中说明事实依据。专业审片观察不写进该记录。
`pass` 和 `fail` 检查必须至少包含一个证据引用；`not_applicable` 允许为空。每个引用的 `artifact_id` 必须存在于 `validator_run_id` 对应 `producer-run.input_artifact_ids`，或等于该运行的 `raw_log_artifact_id`。

### 5.3 `project-branch-state`

| 字段 | 类型 | 必需 |
|---|---|---|
| `project_id` | `Uuid` | 是 |
| `branch_id` | `Uuid` | 是 |
| `state_revision` | `integer` | 是，大于等于 1，使用乐观并发控制 |
| `workflow_state` | 枚举 | 是：`draft_intake`、`media_preflight`、`evidence_preparing`、`source_understanding`、`editorial_planning`、`blueprint_synthesis`、`preview_compiling`、`blueprint_review`、`production_editing`、`professional_risk_review`、`video_review`、`finishing`、`delivery_qc`、`blocked`、`delivered`、`paused`、`cancelled` |
| `active_intake_artifact_id` | `Uuid` | 条件，分支已产生输入快照后出现并指向当前活动快照 |
| `active_blocker_ids` | `array<Uuid>` | 是，指向当前未解决阻断 |
| `pending_review_package_id` | `Uuid` | 条件，仅处于 `blueprint_review` 或 `video_review` 时出现 |
| `active_review_return_route_id` | `Uuid` | 条件，仅存在尚未完成的 `review-return-route` 时出现；状态服务读取路线中的 `return_target`，不复制该枚举 |
| `updated_at` | `Timestamp` | 是 |

`active_intake_artifact_id` 只允许在分支尚未产生过输入快照的 `draft_intake` 省略；一旦创建快照，即使分支进入 `blocked`、`paused`、`cancelled` 或 `delivered` 也保留确切活动快照。`workflow_state=blocked` 时 `active_blocker_ids` 至少一项；其他状态必须为空。处于审核状态时必须出现 `pending_review_package_id`，其他状态省略。活动返回路线完成或被新路线替代后省略 `active_review_return_route_id`。该对象不保存任务进度、模型结果或自由元数据。

### 5.4 `task-run`

允许的 `task_type`：

`media_preflight`、`evidence_prepare`、`source_understanding`、`content_plan`、`audio_plan`、`visual_plan`、`typography_plan`、`blueprint_synthesis`、`capability_probe`、`capability_calibrate`、`preview_plan`、`compile`、`davinci_execute`、`reconcile_outcome`、`timeline_validate`、`render_measure`、`professional_review`、`review_package_build`、`feedback_analyze`、`dependency_graph_build`、`impact_compute`、`finishing_plan`、`delivery_validate`、`delivery_package`。

| 字段 | 类型 | 必需 |
|---|---|---|
| `task_run_id` | `Uuid` | 是 |
| `project_id` | `Uuid` | 是 |
| `branch_id` | `Uuid` | 是 |
| `task_type` | 上述枚举 | 是 |
| `status` | 枚举 | 是：`queued`、`running`、`retry_pending`、`reconciling_unknown`、`blocked`、`paused`、`cancelled`、`failed`、`completed` |
| `predecessor_task_run_id` | `Uuid` | 条件，仅本任务是已证明安全的重试或对账后恢复尝试时出现 |
| `producer_run_id` | `Uuid` | 条件，实际启动生产者后出现 |
| `input_artifact_ids` | `array<Uuid>` | 是，本任务实际读取的正式产物 |
| `created_at` | `Timestamp` | 是 |
| `started_at` | `Timestamp` | 条件，任务开始后出现 |
| `finished_at` | `Timestamp` | 条件，任务进入终态后出现 |
| `error_code` | `NonEmptyText` | 条件，仅 `failed` 时出现 |
| `error_log_artifact_id` | `Uuid` | 条件，仅 `failed` 时出现并指向 `stored-file(file_kind=tool_log)` |

条件规则：

- `queued` 时两个执行时间均省略；
- 已开始状态必须有 `started_at`；终态 `cancelled`、`failed`、`completed` 必须有 `finished_at`；
- 只有 `failed` 时两个错误字段必须出现，其他状态必须省略；
- `completed` 只表示任务合同完成，不表示用户接受或审美正确。

任务输出由所有 `producer_run_id` 相同的正式产物反向查询，不在任务记录中复制产物标识。任务尚未启动时没有输出；实际启动后必须出现 `producer_run_id`，因此该查询不会产生歧义。
界面需要的“第几次尝试”由 `predecessor_task_run_id` 链计算，不保存容易与分支重开冲突的计数字段。普通新版本任务必须省略该字段；只有原尝试已确认失败且可安全重试，或结果未知已经安全对账后，才允许创建带前任务引用的新尝试。

### 5.5 `blocker`

| 字段 | 类型 | 必需 |
|---|---|---|
| `blocker_id` | `Uuid` | 是 |
| `project_id` | `Uuid` | 是 |
| `branch_id` | `Uuid` | 是 |
| `kind` | 枚举 | 是：`media_unreadable`、`evidence_unavailable`、`business_decision_required`、`capability_missing`、`compiler_unsupported`、`adapter_unsupported`、`resolve_unavailable`、`outcome_unknown`、`planning_conflict` |
| `source_state` | `project-branch-state.workflow_state` 枚举 | 是 |
| `subject_refs` | `array<ScopeRef>` | 是，至少一项 |
| `owner` | `ResponsibilityOwner` | 是 |
| `reason_code` | `BlockerReasonCode` | 是，必须属于下表中当前 `kind` |
| `explanation` | `NonEmptyText` | 是 |
| `required_resolution_type` | 枚举 | 是：`new_intake`、`evidence_gap_resolution`、`business_decision`、`capability_registry`、`software_revision`、`environment_report`、`reconciliation_report`、`new_editorial_plan` |
| `resume_state` | 恢复状态枚举 | 是：`media_preflight`、`evidence_preparing`、`source_understanding`、`editorial_planning`、`blueprint_synthesis`、`preview_compiling`、`production_editing`、`finishing`、`delivery_qc` |
| `created_by_run_id` | `Uuid` | 是 |
| `created_at` | `Timestamp` | 是 |

`BlockerReasonCode` 与解决类型组合：

| `kind` | 允许的 `reason_code` | 允许的 `owner` | 允许的 `required_resolution_type` |
|---|---|---|---|
| `media_unreadable` | `file_missing`、`access_denied`、`probe_failed`、`decode_failed`、`read_failed`、`fingerprint_failed` | `user`、`media_evidence` | `new_intake`、`software_revision` |
| `evidence_unavailable` | `extraction_failed`、`unsupported_evidence_kind`、`source_range_unavailable`、`evidence_dependency_unavailable` | `user`、`media_evidence` | `evidence_gap_resolution`、`new_intake`、`software_revision` |
| `business_decision_required` | `missing_hard_constraint`、`missing_required_asset`、`unresolved_business_fact` | `user` | `business_decision`、`new_intake` |
| `capability_missing` | `no_matching_capability`、`dependency_failed`、`parameter_schema_missing`、`representation_unavailable` | `user`、`capability` | `capability_registry`、`new_editorial_plan` |
| `compiler_unsupported` | `operation_schema_missing`、`blueprint_construct_unsupported` | `compiler` | `software_revision` |
| `adapter_unsupported` | `tool_missing`、`operation_not_supported` | `davinci_adapter` | `software_revision`、`environment_report` |
| `resolve_unavailable` | `process_unavailable`、`database_unavailable`、`project_unavailable`、`environment_drift`、`output_unwritable` | `environment_operator` | `environment_report` |
| `outcome_unknown` | `timeout_after_write`、`connection_lost_after_write`、`incomplete_tool_result` | `davinci_adapter` | `reconciliation_report` |
| `planning_conflict` | `hard_requirement_conflict`、`cross_domain_conflict`、`unresolved_business_decision` | `user`、`content`、`audio`、`visual`、`typography`、`blueprint` | `new_editorial_plan`、`business_decision` |

`blocker-resolution`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `resolution_id` | `Uuid` | 是 |
| `blocker_id` | `Uuid` | 是 |
| `result` | 枚举 | 是：`resolved`、`not_resolved` |
| `resolution_artifact_ids` | `array<Uuid>` | 是，指向与 `required_resolution_type` 匹配的解决产物 |
| `resolved_by_run_id` | `Uuid` | 是 |
| `created_at` | `Timestamp` | 是 |

状态服务只有在 `blocker-resolution.result=resolved` 且解决产物通过适用验证时才能恢复。
`resolved` 时 `resolution_artifact_ids` 至少一项，状态服务从原阻断的 `resume_state` 恢复；`not_resolved` 时项目保持阻断。解决记录不复制可从阻断确定的恢复状态。

`required_resolution_type` 与允许的解决产物严格对应：

| `required_resolution_type` | `resolution_artifact_ids` 允许的类型或记录 | 附加条件 |
|---|---|---|
| `new_intake` | `project-intake` | 必须是阻断后创建的新快照；媒体问题还需新的 `technical-preflight-report` 通过 |
| `evidence_gap_resolution` | `evidence-gap-resolution`、新版 `evidence-package` | 两者都必须出现且互相引用同一缺口 |
| `business_decision` | `project-intake` 或 `planning-conflict-resolution` | 必须包含用户独有事实、约束或显式选项；不能由模型代填 |
| `capability_registry` | `capability-registry` | 必须包含能够满足缺口的已验证能力修订 |
| `software_revision` | `stored-file(file_kind=validation_evidence)` | 文件中保存构建标识和针对原失败检查的通过证据；实际构建版本另记入解决运行 |
| `environment_report` | `resolve-environment-report` | 对应环境失败检查必须重新通过 |
| `reconciliation_report` | `resolve-reconciliation-report` | 结果必须为 `safe_to_resume` 或 `safe_to_retry` |
| `new_editorial_plan` | `content-edit-plan`、`audio-rhythm-plan`、`visual-design-plan`、`typography-plan`、`edit-blueprint` 中与阻断责任方匹配的一种 | 必须把相应 `planning-conflict-resolution` 作为直接输入 |

表外组合必须验证失败。运行记录不是正式产物时，`resolution_artifact_ids` 指向承载其原始证据的 `stored-file`，并通过 `resolved_by_run_id` 回链确切运行；不得把任意日志当作解决证据。

## 6. 项目输入合同

### 6.1 `project-intake`

写入者：项目接口与状态服务。

输入：`source_review_decision -> review-decision [0..n]`。初次提交通常为空；由审核反馈新增或更新要求时，所有 `source=review_decision` 的要求必须与这些输入一一对应。修改时另通过公共外层 `predecessor_artifact_id` 连接旧快照。

`Requirement`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `requirement_id` | `Uuid` | 是 |
| `original_text` | `NonEmptyText` | 是 |
| `source` | 枚举 | 是：`user_text`、`uploaded_document`、`review_decision` |
| `source_asset_id` | `Uuid` | 条件，仅 `source=uploaded_document` 时出现并指向当前输入中的文档素材 |
| `source_review_decision_id` | `Uuid` | 条件，仅 `source=review_decision` 时出现并指向对应输入审核决定 |
| `strength` | 枚举 | 是：`hard_constraint`、`preference`、`reference_direction`、`open_suggestion`、`unspecified` |
| `scope_refs` | `array<ScopeRef>` | 是，项目级要求使用 `whole_project` |
| `supersedes_requirement_id` | `Uuid` | 条件，仅本要求明确替代旧要求时出现并指向当前分支更早快照 |

`AssetRelation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `relation_type` | 枚举 | 是：`continuation`、`alternate_take`、`same_event`、`paired_audio`、`paired_visual`、`supports_script`、`custom` |
| `target_asset_id` | `Uuid` | 是 |
| `note` | `NonEmptyText` | 条件，`custom` 时必须出现；其他关系只有用户提供补充说明时出现 |

`ProjectAsset`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_id` | `Uuid` | 是 |
| `media_revision_id` | `Uuid` | 是 |
| `storage_object_id` | `Uuid` | 是，项目服务解析为本地资源 |
| `original_filename` | `NonEmptyText` | 是，仅展示，不作为身份 |
| `media_type` | 枚举 | 是：`video`、`audio`、`image`、`document` |
| `asset_role` | 枚举 | 是：`editable_source`、`reference_only`、`music`、`voiceover`、`sound_effect`、`brand_asset`、`script_or_notes`、`delivery_resource` |
| `group_ids` | `array<Uuid>` | 是，只能指向同一输入快照 `asset_groups` |
| `user_note` | `NonEmptyText` | 条件，用户确实提供逐素材说明时出现；素材理解和内容规划读取 |
| `relations` | `array<AssetRelation>` | 是，用户没有声明任何素材关系时允许为空，表示本快照已完整保存该素材的关系输入 |

`AssetGroup`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `group_id` | `Uuid` | 是 |
| `name` | `NonEmptyText` | 是 |
| `note` | `NonEmptyText` | 条件，用户提供分组解释时出现 |

`DurationConstraint`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `minimum_ms` | `integer` | 条件，存在最短时长约束时出现且大于等于 0 |
| `target_ms` | `integer` | 条件，存在目标时长时出现且大于等于 0 |
| `maximum_ms` | `integer` | 条件，存在最长时长约束时出现且大于等于 0 |

至少出现一项；所有出现的值按最小、目标、最大顺序单调不降，例如省略目标时仍要求 `minimum_ms <= maximum_ms`。

`DeliverableSpec`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `deliverable_id` | `Uuid` | 是 |
| `name` | `NonEmptyText` | 是 |
| `relationship_to_master` | 枚举 | 是：`master`、`technical_derivative`、`aspect_adaptation`、`language_variant`、`audio_layout_variant`、`creative_branch` |
| `parent_deliverable_id` | `Uuid` | 条件，非 `master` 时出现并指向同一快照中的父交付版本 |
| `width` | `integer` | 是，大于 0 |
| `height` | `integer` | 是，大于 0 |
| `frame_rate` | `FrameRate` | 是 |
| `duration` | `DurationConstraint` | 是 |
| `delivery_profile_id` | `RegisteredSpecId` | 条件，用户已经指定交付技术要求，或当前快照将用于请求交付时出现 |
| `subtitle_mode` | 枚举 | 条件，用户已经明确字幕交付方式，或当前快照将用于请求交付时出现：`none`、`burn_in`、`sidecar`、`both` |
| `language` | `LanguageTag` | 条件，语言版本或字幕模式需要语言标识时出现 |

`delivery_profile_id` 必须解析到版本控制、只增不改的交付技术配置登记表。登记项使用 `DeliveryProfileDefinition`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `delivery_profile_id` | `RegisteredSpecId` | 是 | 登记表内唯一；项目接口、编译器和质检解析 |
| `container_spec_id` | `RegisteredSpecId` | 是 | 指向封闭容器规格 |
| `video_codec_spec_id` | `RegisteredSpecId` | 是 | 指向包含编码器、配置、级别、像素格式和码率策略的封闭视频编码规格 |
| `audio_codec_spec_id` | `RegisteredSpecId` | 是 | 指向包含编码器、样本格式和码率策略的封闭音频编码规格 |
| `audio_sample_rate_hz` | `integer` | 是 | 大于 0 |
| `audio_layout_spec_id` | `RegisteredSpecId` | 是 | 指向封闭声道数量、顺序和布局规格 |
| `color_space_spec_id` | `RegisteredSpecId` | 是 | 指向封闭输出色彩空间规格 |
| `gamma_spec_id` | `RegisteredSpecId` | 是 | 指向封闭输出伽马规格 |
| `integrated_loudness_target_lufs` | `number` | 条件 | 该交付配置规定节目综合响度目标时出现 |
| `true_peak_ceiling_dbtp` | `number` | 条件 | 该交付配置规定真峰值上限时出现 |

容器、编码和布局规格同样必须是不可变登记项，拒绝未知字段；一个既有 `RegisteredSpecId` 的解析内容不得改变，调整任何值必须创建新标识。自定义配置在项目快照写入前完成登记和结构验证，因此项目中只保存一个可稳定解析的 `delivery_profile_id`，不复制整份定义。

`project-intake.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `project_name` | `NonEmptyText` | 是 |
| `objective` | `NonEmptyText` | 是 |
| `audience` | `NonEmptyText` | 条件，用户提供目标观众时出现 |
| `platforms` | `array<NonEmptyText>` | 条件，用户提供至少一个目标发布平台时出现；去重但保留用户写法 |
| `editorial_context` | `NonEmptyText` | 条件，用户提供脚本、背景或剪辑思路时出现 |
| `requirements` | `array<Requirement>` | 是，用户没有提出可独立追踪要求时允许为空 |
| `assets` | `array<ProjectAsset>` | 是，至少一项 |
| `asset_groups` | `array<AssetGroup>` | 是，用户没有创建分组时允许为空 |
| `deliverables` | `array<DeliverableSpec>` | 是，至少一项 |

唯一性：所有要求、素材、媒体修订、分组和交付标识在快照内唯一；`media_revision_id` 在整个产物存储中全局唯一。`assets` 和 `asset_groups` 的数组顺序就是用户当前排序，不能另存或推导第二套序号；同一数组内不得重复。
交付版本必须恰好包含一个 `master`。所有非母版必须引用同一快照中的父交付版本，父关系不得成环；`language_variant` 必须填写 `language`，出现 `subtitle_mode` 且值不是 `none` 时也必须填写语言。

`delivery_profile_id` 指向不可变、版本化的交付技术配置，其中统一定义容器、视频与音频编码、采样率、声道、色彩空间、伽马以及适用的响度和真峰值目标。项目输入不复制这些可由配置唯一解析的字段。初次蓝图可以暂不具备交付配置；项目接口只有在用户执行 `request_delivery` 前才强制目标版本同时具备 `delivery_profile_id` 和 `subtitle_mode`。用户给出自定义技术要求时，项目接口先登记一份不可变自定义配置，再保存其标识，不把自由技术 Map 塞进输入快照。

时间线权限和可用轨道由代码根据 `asset_role` 唯一推导，不在输入中重复保存：

| `asset_role` | 推导权限 | 允许的 `TrackRole` |
|---|---|---|
| `editable_source` | 可进入蓝图 | `video_primary`、`video_secondary`、`video_overlay`、`dialogue`、`natural_sound`、`ambience` |
| `reference_only` | 禁止进入成片 | 无 |
| `music` | 仅音乐用途 | 仅 `music` |
| `voiceover` | 仅配音用途 | 仅 `voiceover` |
| `sound_effect` | 仅声音设计用途 | `sound_effect`、`ambience` |
| `brand_asset` | 仅品牌视觉用途 | `video_overlay`、`graphics`、`title` |
| `script_or_notes` | 禁止作为媒体片段 | 无 |
| `delivery_resource` | 仅交付阶段 | `video_overlay`、`graphics`、`title`、`music`、`sound_effect` |

`media_type` 必须能够承载所选角色和轨道；例如图片不能进入声音轨，纯音频不能进入视频轨。角色与媒体类型冲突时输入快照验证失败，不由下游猜测。

## 7. 技术预检与证据合同

### 7.1 `technical-preflight-report`

写入者：媒体证据服务。

输入：

- `project_intake -> project-intake [1]`
- `raw_validation_evidence -> stored-file(file_kind=validation_evidence) [1..n]`

`PreflightCheck`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `check_id` | 枚举 | 是：`exists`、`accessible`、`probe`、`full_decode`、`full_read`、`time_addressable`、`fingerprint` |
| `result` | 枚举 | 是：`pass`、`fail`、`not_applicable` |
| `error_code` | `NonEmptyText` | 条件，仅 `result=fail` 时出现 |
| `error_message` | `NonEmptyText` | 条件，仅 `result=fail` 时出现并保留原始错误摘要 |
| `raw_evidence_artifact_id` | `Uuid` | 条件，`pass` 或 `fail` 时出现并指向直接输入的 `stored-file(file_kind=validation_evidence)` |

`MediaProperties`：

| 字段 | 类型 | 必需 | 条件 |
|---|---|---|---|
| `duration_ticks` | `integer` | 条件 | 视频和音频出现且大于 0；证据服务和范围验证使用 |
| `time_base_numerator` | `integer` | 条件 | 视频和音频出现且大于 0 |
| `time_base_denominator` | `integer` | 条件 | 视频和音频出现且大于 0 |
| `frame_rate` | `FrameRate` | 条件 | 仅视频出现；代理、编译和帧映射使用 |
| `width` | `integer` | 条件 | 视频和图片出现且大于 0 |
| `height` | `integer` | 条件 | 视频和图片出现且大于 0 |
| `audio_sample_rate_hz` | `integer` | 条件 | 实际含音轨时出现且大于 0 |
| `audio_channels` | `integer` | 条件 | 实际含音轨时出现且大于 0 |
| `page_count` | `integer` | 条件 | 分页文档且可取得页数时出现并大于 0 |
| `source_timecode` | `NonEmptyText` | 条件 | 媒体确实携带可解析源时间码时出现 |
| `content_sha256` | `Sha256` | 是 | 全部类型 |

`AssetPreflightResult`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_id` | `Uuid` | 是 |
| `checks` | `array<PreflightCheck>` | 是，按媒体类型检查矩阵恰好包含七个登记检查且 `check_id` 不重复 |
| `properties` | `MediaProperties` | 是 |

`technical-preflight-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_results` | `array<AssetPreflightResult>` | 是，必须覆盖输入快照全部素材且不重复 |

每项通过 `asset_id` 回读输入快照中的唯一 `media_revision_id` 和 `media_type`，不在报告中复制。逐素材结果和项目总结果均由适用 `checks` 是否全部为 `pass` 确定性计算，不保存汇总字段；`G01` 直接读取检查项。

每种媒体类型必须且只能出现下列检查；表中“适用”必须为 `pass` 或 `fail`，“不适用”必须为 `not_applicable`：

| 检查 | 视频 | 音频 | 图片 | 文档 |
|---|---|---|---|---|
| `exists`、`accessible`、`probe`、`fingerprint` | 适用 | 适用 | 适用 | 适用 |
| `full_decode` | 适用 | 适用 | 不适用 | 不适用 |
| `full_read` | 不适用 | 不适用 | 适用 | 适用 |
| `time_addressable` | 适用 | 适用 | 不适用 | 不适用 |

### 7.2 `evidence-package`

写入者：媒体证据服务。

输入：

- `project_intake -> project-intake [1]`
- `technical_preflight -> technical-preflight-report [1]`
- `derived_evidence_file -> stored-file(file_kind=proxy_media、transcript、frame_image 或 measurement_data) [0..n]`

`EvidencePreparationStatus`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `evidence_kind` | 枚举 | 是：`continuous_media`、`transcript`、`frame_index`、`audio_analysis`、`music_analysis` |
| `status` | 枚举 | 是：`available`、`not_applicable`、`failed` |
| `failure_reason` | `NonEmptyText` | 条件，仅 `status=failed` 时出现并说明该证据种类的实际失败 |

`AssetEvidenceCoverage`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_id` | `Uuid` | 是 |
| `evidence_statuses` | `array<EvidencePreparationStatus>` | 是，五种 `evidence_kind` 各出现一次 |
| `proxy_mapping_id` | `Uuid` | 条件，实际生成代理时出现并指向本包映射 |
| `sync_alignment_ids` | `array<Uuid>` | 条件，至少存在一项通过验证且涉及该素材的同步对齐时出现，至少一项 |

`ProxyMapping`：

`ProxyMappingKind` 只允许 `frame_exact`、`audio_sample_exact`。

| 字段 | 类型 | 必需 |
|---|---|---|
| `proxy_mapping_id` | `Uuid` | 是 |
| `media_revision_id` | `Uuid` | 是 |
| `proxy_artifact_id` | `Uuid` | 是，指向 `stored-file(file_kind=proxy_media)` |
| `proxy_time_base_numerator` | `integer` | 是，大于 0 |
| `proxy_time_base_denominator` | `integer` | 是，大于 0 |
| `source_start_tick` | `integer` | 是，大于等于 0 |
| `proxy_start_tick` | `integer` | 是，大于等于 0 |
| `mapping_kinds` | `array<ProxyMappingKind>` | 是，至少一项 |
| `validation_id` | `Uuid` | 是，证明代理可回链原片 |

`SyncAlignment`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `sync_alignment_id` | `Uuid` | 是 |
| `method` | 枚举 | 是：`embedded_timecode`、`waveform`、`user_marker` |
| `primary_anchor` | `SourceTimeRange` | 是 |
| `secondary_anchor` | `SourceTimeRange` | 是 |
| `offset_seconds_numerator` | `integer` | 是，可为负 |
| `offset_seconds_denominator` | `integer` | 是，大于 0 |
| `drift_ppm` | `number` | 是 |
| `evidence_ref_ids` | `array<Uuid>` | 是，至少一项且指向本证据包 `evidence_refs` |
| `validation_id` | `Uuid` | 是，指向证明该对齐可供下游使用的通过验证记录 |

`evidence-package.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `evidence_refs` | `array<EvidenceRef>` | 是，至少一项 |
| `asset_coverage` | `array<AssetEvidenceCoverage>` | 是，至少一项并覆盖全部输入资产 |
| `proxy_mappings` | `array<ProxyMapping>` | 条件，至少实际生成一个代理时出现，至少一项 |
| `sync_alignments` | `array<SyncAlignment>` | 条件，至少存在一个通过验证的同步对齐时出现，至少一项 |

证据包只保存客观证据、候选边界和访问引用，不保存精选片段、切点或模板决定。
普通带正确内嵌声音的媒体不得创建同步记录。只有项目关系或用户要求明确启用同步时才进行对齐；候选和被拒绝结果留在运行日志，`sync_alignments` 只保存已有通过验证记录的可用对齐。没有可用对齐时省略 `sync_alignments` 和各覆盖项的 `sync_alignment_ids`；是否曾尝试及失败原因由任务运行和原始证据保存。
偏移约定：忽略漂移时，`secondary_time + offset = primary_time`；`drift_ppm` 表示次素材相对主素材每百万单位的线性时基偏差。非线性漂移不能用本结构伪装，必须生成多个已验证对齐段或阻断。
每个覆盖项通过 `asset_id` 回读输入快照中的唯一媒体修订。出现 `AssetEvidenceCoverage.proxy_mapping_id` 时必须指向本包映射且代理证据状态可用；未生成代理时省略。失败原因与对应证据种类保存在同一个 `EvidencePreparationStatus` 中，不另存无法逐项对应的汇总原因。
代理映射的源时间基准从直接输入预检报告中按 `media_revision_id` 读取；代理时间基准只能从派生文件取得，因此保留在映射中。二者不重复保存。

### 7.3 只读证据访问

证据访问用途枚举：`source_understanding`、`editorial_planning`、`professional_review`、`technical_validation`。

`EvidenceAccessHeader`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `evidence_ref_id` | `Uuid` | 是，必须存在于输入证据包 |
| `source_locator` | `SourceLocator` | 是 |
| `content_sha256` | `Sha256` | 是 |

访问用途是请求参数，不在响应中回显。证据生产运行由 `evidence_ref_id` 唯一解析；`source_locator` 和 `content_sha256` 保留是为了让调用者核对本次实际返回范围和内容，没有被服务静默换成另一证据修订。

`TranscriptSegment`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `source_range` | `SourceTimeRange` | 是 |
| `text` | `NonEmptyText` | 是 |
| `speaker_label` | `NonEmptyText` | 条件，存在可靠说话人标签时出现 |
| `language` | `LanguageTag` | 条件，存在可靠语言识别结果时出现 |
| `evidence_ref_id` | `Uuid` | 是，`kind=transcript` |

没有可靠说话人或语言结果时省略对应字段。当前消费者不需要区分“未尝试”和“尝试后仍未知”，因此不得写 `null` 或占位标签。

`FrameSample`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `source_locator` | `SourceLocator` | 是，视频帧使用最小可寻址时间范围；图片使用静态资产 |
| `evidence_ref_id` | `Uuid` | 是，`kind=frame` |

图像文件由 `evidence_ref_id` 对应 `EvidenceRef.resource_artifact_id` 唯一解析，不复制文件标识。帧样本只在本次访问响应中使用，没有外部对象引用，因此不创建额外样本标识。

`TimedMeasurement`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `source_range` | `SourceTimeRange` | 是 |
| `measurement_kind` | 枚举 | 是：`speech_activity`、`shot_boundary_probability`、`motion_magnitude`、`integrated_loudness`、`short_term_loudness`、`true_peak`、`audio_energy`、`silence`、`tempo_bpm`、`beat`、`downbeat`、`music_section`、`ocr_text` |
| `number_value` | `number` | 条件，仅数值型测量出现 |
| `boolean_value` | `boolean` | 条件，仅布尔型测量出现 |
| `text_value` | `NonEmptyText` | 条件，仅文字或类别型测量出现 |
| `unit` | 枚举 | 是：`boolean`、`ratio`、`lufs`、`dbtp`、`dbfs`、`bpm`、`category`、`text` |
| `evidence_ref_id` | `Uuid` | 是，`kind=measurement` |

测量元素由证据引用、种类和源范围唯一定位，仅作为访问响应返回，不创建没有下游引用者的临时标识。

值与单位必须按下表组合，并且只出现一个值字段：

| `measurement_kind` | 使用的值字段 | `unit` |
|---|---|---|
| `speech_activity`、`silence`、`beat`、`downbeat` | `boolean_value` | `boolean` |
| `shot_boundary_probability`、`motion_magnitude` | `number_value`，范围 0 到 1 | `ratio` |
| `integrated_loudness`、`short_term_loudness` | `number_value` | `lufs` |
| `true_peak` | `number_value` | `dbtp` |
| `audio_energy` | `number_value` | `dbfs` |
| `tempo_bpm` | `number_value`，大于 0 | `bpm` |
| `music_section` | `text_value` | `category` |
| `ocr_text` | `text_value` | `text` |

允许操作、参数和成功返回：

| 操作 | 必需参数 | 成功返回 |
|---|---|---|
| 连续视频片段 | `evidence_package_id`、`SourceTimeRange`、访问用途 | `EvidenceAccessHeader` 和本次响应的只读视频字节流；流的范围与指纹必须和响应头一致 |
| 连续音频范围 | `evidence_package_id`、`SourceTimeRange`、声道枚举 `all`、`left`、`right`、`channel_index`；选择索引时另传非负 `channel_index` | `EvidenceAccessHeader` 和本次响应的只读音频字节流；流的范围与指纹必须和响应头一致 |
| 帧序列或静态图片 | `evidence_package_id`、`SourceLocator`、访问用途；时序范围另传大于 0 的采样间隔 tick，静态资产省略该参数 | `EvidenceAccessHeader`、按时间排序的 `array<FrameSample>`；静态资产恰好一项 |
| 逐字稿范围 | `evidence_package_id`、`SourceTimeRange`、访问用途 | `EvidenceAccessHeader`、按时间排序且不重叠的 `array<TranscriptSegment>` |
| 测量范围 | `evidence_package_id`、`SourceTimeRange`、非空测量种类数组、访问用途 | `EvidenceAccessHeader`、按时间排序的 `array<TimedMeasurement>` |
| 证据回链 | `evidence_package_id`、`evidence_ref_id` | 完整 `EvidenceRef` 和对应 `stored-file` 标识；源媒体证据返回项目存储对象标识 |

服务不得静默截断。请求超限时不返回成功对象，而返回严格错误 `EvidenceAccessLimitError`：`error_code=range_too_large`、`requested_range: SourceTimeRange`、`maximum_duration_ticks: integer`、`suggested_ranges: array<SourceTimeRange>`。建议范围必须完整覆盖原请求且互不重叠。

### 7.4 `evidence-gap-request`

写入者：提出缺口的专业责任。

输入：

- `evidence_package -> evidence-package [1]`
- `blocked_artifact -> 被阻断正式输出的最近前版本 [0..1]`

`GapSubject`：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `kind` | 枚举 | 是 | `existing_decision`、`pending_output_field` |
| `decision_id` | `Uuid` | 条件 | 仅 `existing_decision` 时出现 |
| `target_artifact_type` | 正式产物类型枚举 | 条件 | 仅 `pending_output_field` 时出现 |
| `target_json_pointer` | `JsonPointer` | 条件 | 仅 `pending_output_field` 时出现；只能指向该类型 `data` 的固定属性路径，禁止数字数组下标 |

| `data` 字段 | 类型 | 必需 |
|---|---|---|
| `subjects` | `array<GapSubject>` | 是，至少一项 |
| `target_source` | `SourceLocator` | 是 |
| `evidence_kind` | 枚举 | 是：`source_media`、`transcript`、`frame`、`measurement` |
| `context_before_ticks` | `integer` | 条件，仅 `target_source.kind=timed_range` 且确实需要向前扩展时出现并大于 0 |
| `context_after_ticks` | `integer` | 条件，仅 `target_source.kind=timed_range` 且确实需要向后扩展时出现并大于 0 |
| `existing_evidence_ref_ids` | `array<Uuid>` | 条件，已经检查过至少一项但仍不足时出现，至少一项；请求的证据种类完全不存在时省略 |
| `why_existing_evidence_fails` | `NonEmptyText` | 是 |
| `blocked_output_type` | 正式产物类型枚举 | 是 |
| `resolution_owner` | `ResponsibilityOwner` | 是，只允许 `media_evidence` 或 `user` |
| `blocking` | `boolean` | 是 |

只有 `blocking=true`、所有主题引用有效且确实阻断登记输出字段时才改变项目状态。非阻断未知继续进入下游。
上下文扩展字段省略时表示该方向不扩展；`target_source.kind=static_asset` 时两个字段都必须省略。
主题责任方由代码按决定域或目标产物字段登记解析，不在模型请求中重复保存。`resolution_owner=user` 只允许缺少原始素材、用户独有事实或用户控制的访问权限；可由媒体服务重试、补算或使用现有文件取得的证据必须为 `media_evidence`。

### 7.5 `evidence-gap-resolution`

写入者：媒体证据服务。用户提供的新事实或素材先由项目接口形成新输入快照，媒体证据服务再记录解决结果。

输入：

- `gap_request -> evidence-gap-request [1]`
- `new_intake -> project-intake [0..1]`
- `updated_evidence_package -> evidence-package [0..1]`

| `data` 字段 | 类型 | 必需 |
|---|---|---|
| `outcome` | 枚举 | 是：`resolved`、`partial`、`unavailable` |
| `new_evidence_ref_ids` | `array<Uuid>` | 条件，仅 `resolved` 或 `partial` 时出现，至少一项且只能指向 `updated_evidence_package` 中相对缺口输入证据包新增的证据 |
| `unresolved_reason` | `NonEmptyText` | 条件，`partial` 或 `unavailable` 时出现 |

`resolved` 时必须有 `updated_evidence_package` 和 `new_evidence_ref_ids`；`partial` 时同样必须有新版证据包和新增证据；`unavailable` 时新版证据包允许为空并省略 `new_evidence_ref_ids`。存在 `new_intake` 时，新版证据包必须以该快照及其通过的预检为输入。

## 8. 素材理解合同

### 8.1 `source-understanding`

写入者：素材理解责任。

输入：

- `project_intake -> project-intake [1]`
- `evidence_package -> evidence-package [1]`

`EvidenceBackedStatement`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `statement_id` | `Uuid` | 是 |
| `text` | `NonEmptyText` | 是 |
| `evidence_ref_ids` | `array<Uuid>` | 是，至少一项 |

`ModalityObservation`：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `status` | 枚举 | 是 | `observed`、`not_applicable`、`unavailable` |
| `description` | `NonEmptyText` | 条件 | 仅 `observed` 时出现 |
| `evidence_ref_ids` | `array<Uuid>` | 条件 | 仅 `observed` 时出现且至少一项 |
| `unavailable_reason` | `NonEmptyText` | 条件 | 仅 `unavailable` 时出现 |

`observed` 时出现 `description` 和证据；`not_applicable` 时三个条件字段都省略；`unavailable` 时只出现 `unavailable_reason`。

`Interpretation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `interpretation_id` | `Uuid` | 是 |
| `text` | `NonEmptyText` | 是 |
| `evidence_ref_ids` | `array<Uuid>` | 是，至少一项 |
| `alternative_explanations` | `array<NonEmptyText>` | 条件，同一证据存在至少一个实质不同解释时出现，至少一项 |
| `uncertainty` | 枚举 | 是：`supported`、`ambiguous` |

`uncertainty=ambiguous` 时必须出现 `alternative_explanations`；`supported` 时只有确实存在仍值得下游比较的替代解释才出现。

`PotentialFunction`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `kind` | 枚举 | 是：`establish`、`explain`、`prove`、`reaction`、`contrast`、`transition`、`climax`、`resolve`、`atmosphere`、`other` |
| `explanation` | `NonEmptyText` | 是 |

`TemporalUnit`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `unit_id` | `Uuid` | 是 |
| `source_locator` | `SourceLocator` | 是 |
| `observable_facts` | `array<EvidenceBackedStatement>` | 是，至少一项 |
| `interpretations` | `array<Interpretation>` | 条件，至少形成一个解释时出现，至少一项 |
| `visual_observation` | `ModalityObservation` | 是 |
| `audio_observation` | `ModalityObservation` | 是 |
| `motion_observation` | `ModalityObservation` | 是 |
| `continuity_notes` | `array<EvidenceBackedStatement>` | 条件，存在下游需要使用的连续性事实时出现，至少一项 |
| `potential_functions` | `array<PotentialFunction>` | 条件，存在至少一个可说明的潜在剪辑用途时出现，至少一项 |

`UnknownItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `unknown_id` | `Uuid` | 是 |
| `scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `description` | `NonEmptyText` | 是 |

未知项只保存尚不能确定的内容和范围。是否需要补证据、是否阻断以及由谁解决，分别由 `evidence-gap-request` 和阻断记录表达；素材理解产物不复制运行时结论。

`AssetUnderstanding`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_id` | `Uuid` | 是 |
| `summary` | `NonEmptyText` | 是 |
| `summary_evidence_ref_ids` | `array<Uuid>` | 是，至少一项 |
| `units` | `array<TemporalUnit>` | 是，全部应理解素材至少一项；单张图片恰好一项，视频、音频和文档按自然内容边界可有多项 |
| `unknowns` | `array<UnknownItem>` | 条件，存在尚不能确定但下游需要知晓的事项时出现，至少一项 |

`CrossAssetRelation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `relation_id` | `Uuid` | 是 |
| `relation_type` | 枚举 | 是：`same_event`、`alternate_view`、`continuation`、`cause_effect`、`contrast`、`audio_visual_pair`、`replacement_candidate` |
| `unit_ids` | `array<Uuid>` | 是，至少两项且全部指向本产物 `TemporalUnit` |
| `explanation` | `NonEmptyText` | 是 |
| `evidence_ref_ids` | `array<Uuid>` | 是，至少一项且指向输入证据包中支持跨素材关系的证据 |

`source-understanding.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `asset_understandings` | `array<AssetUnderstanding>` | 是，与当前输入快照全部 `assets` 一一对应 |
| `cross_asset_relations` | `array<CrossAssetRelation>` | 条件，存在至少一个跨素材关系时出现，至少一项 |

不得输出当前影片的最终精选片段、结构、音乐、模板或 DaVinci 操作。
每个素材理解项通过 `asset_id` 和直接输入快照解析唯一媒体修订；单元中的 `SourceLocator` 再绑定确切物理修订，不在素材摘要层重复保存。第一遍观看笔记属于工作方法，必要时写入生产运行工作记录；正式产物只保留下游消费的素材摘要、时序单元、未知和跨素材关系。

### 8.2 `source-index`

写入者：素材理解责任。

输入：`source_understanding -> source-understanding [1]`。

`SourceIndexEntry`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `unit_id` | `Uuid` | 是，必须存在于素材理解 |
| `source_locator` | `SourceLocator` | 是，必须等于对应素材理解单元定位 |
| `search_terms` | `array<NonEmptyText>` | 是，至少一项；供索引检索的对象、事件、动作、声音和功能词，去重后保留规范写法 |
| `function_kinds` | `array<PotentialFunction.kind>` | 条件，对应素材理解单元存在潜在剪辑用途时出现，至少一项 |
| `safe_trim_before_ticks` | `integer` | 条件，时序媒体出现且大于等于 0；表示从单元起点向前可扩展的本素材时基 tick 数 |
| `safe_trim_after_ticks` | `integer` | 条件，时序媒体出现且大于等于 0；表示从单元终点向后可扩展的本素材时基 tick 数 |

`ComparisonSet`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `comparison_set_id` | `Uuid` | 是 |
| `comparison_dimension` | 枚举 | 是：`same_content`、`same_action`、`same_event`、`same_function`、`alternate_view`、`replacement_candidate`、`other` |
| `entry_unit_ids` | `array<Uuid>` | 是，至少两项且全部指向本索引条目的 `unit_id` |
| `explanation` | `NonEmptyText` | 是 |

`source-index.data`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `entries` | `array<SourceIndexEntry>` | 是，至少一项 | 轻量检索和候选定位使用；必须覆盖输入素材理解中的全部时序单元，不得复制完整素材理解文本 |
| `comparison_sets` | `array<ComparisonSet>` | 条件，至少存在一组可横向比较单元时出现且至少一项 | 候选横向比较使用；标识唯一 |

`source-index` 是轻量检索投影，因此不重复保存可从素材理解或项目输入可靠取得的证据标识、时间线权限和比较集合反向标识。内容规划必须回读输入快照验证素材权限，并回读素材理解取得事实与证据。

## 9. 专业规划合同

专业计划、蓝图和收尾运行可以同时消费多份 `replan-request`。同一次运行接收的请求必须解析到该产物类型的同一责任方，允许修改范围可以不相交但不得互相冲突；编排器先合并其保护范围和验收条件，再启动一次新版本生成。不同责任方的请求不得塞进同一次模型调用。

### 9.1 `content-edit-plan`

写入者：内容规划责任。

输入：

- `project_intake -> project-intake [1]`
- `evidence_package -> evidence-package [1]`
- `source_understanding -> source-understanding [1]`
- `source_index -> source-index [1]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`

Stringout、Paper Edit 和条件性 Radio Edit 是内容规划责任内部的工作方法，不是下游运行合同。需要留存完整推演时，由 `producer-run.raw_log_artifact_id` 指向只读工作记录；主产物只保存下游实际消费的结构、内容块、精选结果和专业决定。不得因某次运行使用了这些方法，就把完整中间卡片复制进 `content-edit-plan.data`。

`ContentSequence`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `sequence_id` | `Uuid` | 是 |
| `purpose` | `NonEmptyText` | 是 |
| `viewer_state_before` | `NonEmptyText` | 是 |
| `viewer_state_after` | `NonEmptyText` | 是 |
| `duration` | `DurationConstraint` | 是 |
| `decision_id` | `Uuid` | 是 |

`ContentBlock`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `content_block_id` | `Uuid` | 是 |
| `sequence_id` | `Uuid` | 是 |
| `function` | `NonEmptyText` | 是 |
| `duration` | `DurationConstraint` | 是 |
| `decision_id` | `Uuid` | 是 |

`Selection`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `selection_id` | `Uuid` | 是 |
| `target_content_block_id` | `Uuid` | 是 |
| `source_locator` | `SourceLocator` | 是 |
| `status` | 枚举 | 是：`selected`、`alternate`、`reserve` |
| `reason` | `NonEmptyText` | 是 |
| `decision_id` | `Uuid` | 是 |

`content-edit-plan.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `promise_decision_id` | `Uuid` | 是，必须指向 `decisions` 中一个 `domain=content` 的决定 |
| `decisions` | `array<DecisionRecord>` | 是，至少一项 |
| `sequences` | `array<ContentSequence>` | 是，至少一项 |
| `content_blocks` | `array<ContentBlock>` | 是，至少一项 |
| `selections` | `array<Selection>` | 是，当前内容结构确实不使用任何项目源素材时允许为空 |

每个 `Selection.target_content_block_id` 必须指向本计划内容块；一个内容块可以按蓝图顺序使用多个 `status=selected` 的片段。没有已选素材候选时，内容块决定必须明确说明它是纯文字、纯声音、待补素材或其他无媒体精选结构。被否决候选属于工作推演，只写入运行工作记录，不进入正式计划。
`sequences` 的数组顺序就是影片结构顺序；`content_blocks` 必须先按所属序列顺序、再按块在序列中的顺序排列。不得另存可由数组位置确定的 `order`。Stringout、文字剪辑和声音剪辑可以影响这些正式结果，但下游不读取其工作笔记。

### 9.2 `audio-rhythm-plan`

写入者：声音节奏责任。

输入：

- `project_intake -> project-intake [1]`
- `source_understanding -> source-understanding [1]`
- `content_edit_plan -> content-edit-plan [1]`
- `evidence_package -> evidence-package [1]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`

`MusicCandidate`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `music_candidate_id` | `Uuid` | 是 |
| `source_range` | `SourceTimeRange` | 是 |
| `status` | 枚举 | 是：`selected`、`alternate` |
| `functional_role` | `NonEmptyText` | 是 |
| `structure_notes` | `NonEmptyText` | 是 |
| `conflict_notes` | `array<NonEmptyText>` | 条件，存在至少一个与内容、声音或用户要求的具体冲突时出现，至少一项 |
| `decision_id` | `Uuid` | 是 |

`AudioSection`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `audio_section_id` | `Uuid` | 是 |
| `content_block_ids` | `array<Uuid>` | 是，至少一项且全部指向输入内容计划的内容块 |
| `dominant_layer` | 枚举 | 是：`dialogue`、`voiceover`、`natural_sound`、`music`、`sound_effect`、`silence`、`mixed` |
| `music_candidate_id` | `Uuid` | 条件，该声音段落实际使用项目音乐时出现 |
| `phrase_strategy` | `NonEmptyText` | 是 |
| `energy_intent` | `NonEmptyText` | 是 |
| `decision_id` | `Uuid` | 是 |

`AudioCue`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `audio_cue_id` | `Uuid` | 是 |
| `content_block_id` | `Uuid` | 是 |
| `cue_type` | 枚举 | 是：`j_cut`、`l_cut`、`sound_bridge`、`music_in`、`music_out`、`accent`、`silence`、`sound_effect` |
| `timing_relation` | 枚举 | 是：`on_event`、`before_event`、`after_event`、`through_event` |
| `offset_ms` | `integer` | 是，可为负 |
| `decision_id` | `Uuid` | 是 |

`audio-rhythm-plan.data`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `decisions` | `array<DecisionRecord>` | 是 | 所有元素 `domain=audio`；蓝图和反馈使用 |
| `music_candidates` | `array<MusicCandidate>` | 是 | 没有音乐需求时允许为空 |
| `audio_sections` | `array<AudioSection>` | 是 | 必须覆盖所有具有声音策略的内容块 |
| `audio_cues` | `array<AudioCue>` | 是 | 没有特殊声音衔接时允许为空 |

音乐候选只能引用 `asset_role=music` 的时序范围。出现 `AudioSection.music_candidate_id` 时必须指向 `status=selected` 的候选，并明确表示该段使用项目音乐；`dominant_layer=music` 时必须出现，`dominant_layer=silence` 时必须省略，其他主导层按是否存在从属音乐决定。备选音乐不进入当前声音段落。声音段落可跨多个内容块，但同一内容块在相同目标时间不得出现相互矛盾的主导层决定。
被否决音乐只属于比较过程，保存在运行工作记录；正式声音计划只保留当前选择和仍可能被反馈启用的实质备选。
`AudioCue.offset_ms` 以内容块内被描述事件为零点：负值表示提前，零表示同时，正值表示延后；它必须与 `timing_relation` 一致，`through_event` 表示声音跨过事件零点，具体起止范围由蓝图给出。

### 9.3 `visual-design-plan`

写入者：视觉设计责任。

输入：

- `project_intake -> project-intake [1]`
- `evidence_package -> evidence-package [1]`
- `source_understanding -> source-understanding [1]`
- `content_edit_plan -> content-edit-plan [1]`
- `audio_rhythm_plan -> audio-rhythm-plan [1]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`

`VisualTreatment`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `visual_treatment_id` | `Uuid` | 是 |
| `content_block_id` | `Uuid` | 是 |
| `selection_ids` | `array<Uuid>` | 条件，处理依赖一个或多个输入精选片段时出现，至少一项 |
| `treatment_type` | 枚举 | 是：`source_shot`、`reframe`、`digital_camera_motion`、`speed_change`、`freeze`、`transition`、`motion_graphics`、`split_screen`、`picture_in_picture`、`mask`、`color_direction` |
| `function` | `NonEmptyText` | 是 |
| `timing_intent` | `NonEmptyText` | 是 |
| `direction` | 枚举 | 条件，方向参与效果语义时出现：`in`、`out`、`left`、`right`、`up`、`down` |
| `intensity` | 枚举 | 是：`subtle`、`moderate`、`strong` |
| `duration_ms` | `integer` | 条件，处理需要覆盖默认继承时长时出现且大于 0 |
| `capability_request_id` | `Uuid` | 条件，需要制作能力时出现并指向本计划 `capability_requests` |
| `decision_id` | `Uuid` | 是 |

`CapabilityRequest`：

`CapabilityKind` 只允许：

`reframe`、`digital_camera_motion`、`speed_change`、`freeze`、`transition`、`motion_graphics`、`split_screen`、`picture_in_picture`、`mask`、`subtitle`、`title`、`font`、`color_treatment`、`audio_effect`、`other`。

`CapabilityInputKind` 只允许：

`source_video`、`source_image`、`text`、`mask`、`alpha`、`audio`、`tracking_data`、`brand_asset`。

| 字段 | 类型 | 必需 |
|---|---|---|
| `capability_request_id` | `Uuid` | 是 |
| `capability_kind` | `CapabilityKind` | 是 |
| `functional_intent` | `NonEmptyText` | 是 |
| `required_input_kinds` | `array<CapabilityInputKind>` | 条件，能力确实要求至少一种外部输入时出现，至少一项 |
| `time_behavior` | 枚举 | 是：`instant`、`fixed_duration`、`stretchable`、`loopable`、`source_duration` |
| `minimum_representation_level` | `RepresentationLevel` | 是，不允许 `missing` |

`visual-design-plan.data`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `decisions` | `array<DecisionRecord>` | 是 | 所有元素 `domain=visual` |
| `treatments` | `array<VisualTreatment>` | 是 | 视觉处理意图；不需要处理时允许为空 |
| `capability_requests` | `array<CapabilityRequest>` | 是 | 仅为确实需要制作能力的处理创建 |
| `continuity_constraint_decision_ids` | `array<Uuid>` | 是 | 只能指向 `decisions` 中承担连续性约束的决定 |

出现 `VisualTreatment.capability_request_id` 时必须解析到本计划能力请求；无需额外能力的基础源镜头和颜色方向省略该字段。能力请求描述功能，不得包含具体模板文件名或未校准参数。
`source_shot`、`reframe`、`digital_camera_motion`、`speed_change`、`freeze`、`transition`、`split_screen`、`picture_in_picture` 和 `mask` 必须出现 `selection_ids`；纯生成且不依赖源素材的动态图形省略该字段。
省略 `duration_ms` 表示继承目标内容块或精选片段的完整目标时长；出现时表示显式覆盖时长。`direction` 只有方向确实参与效果语义时出现，不能用方向字段替代 `timing_intent`。`intensity` 由预览规划用于比较同一功能的能力参数范围，不得被代码解释成审美质量等级。

### 9.4 `typography-plan`

写入者：字幕版式责任。

输入：

- `project_intake -> project-intake [1]`
- `content_edit_plan -> content-edit-plan [1]`
- `audio_rhythm_plan -> audio-rhythm-plan [1]`
- `visual_design_plan -> visual-design-plan [1]`
- `evidence_package -> evidence-package [1]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`

`TextEmphasisSpan`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `start_character` | `integer` | 是，大于等于 0，包含 |
| `end_character_exclusive` | `integer` | 是，大于起点，不包含 |
| `role` | 枚举 | 是：`emphasis`、`keyword`、`warning`、`data`、`speaker` |

`TypographyItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `typography_item_id` | `Uuid` | 是 |
| `content_block_id` | `Uuid` | 是 |
| `kind` | 枚举 | 是：`subtitle`、`title`、`lower_third`、`label`、`data`、`callout`、`end_card` |
| `display_text` | `NonEmptyText` | 是 |
| `text_evidence_ref_ids` | `array<Uuid>` | 是，至少一项，指向逐字稿、用户要求或文档文字来源 |
| `emphasis_spans` | `array<TextEmphasisSpan>` | 是，生产者已检查且没有文字强调时允许为空 |
| `layout_intent` | `NonEmptyText` | 是 |
| `font_intent` | `NonEmptyText` | 是 |
| `motion_intent` | `NonEmptyText` | 条件，文字确实需要运动时出现；静态文字省略 |
| `capability_request_id` | `Uuid` | 条件，需要制作能力时出现并指向本计划 `capability_requests` |
| `decision_id` | `Uuid` | 是 |

`typography-plan.data`：

| 字段 | 类型 | 必需 | 规则与消费者 |
|---|---|---|---|
| `decisions` | `array<DecisionRecord>` | 是 | 所有元素 `domain=typography` |
| `items` | `array<TypographyItem>` | 是 | 没有屏幕文字要求时允许为空 |
| `capability_requests` | `array<CapabilityRequest>` | 是 | 只包含字幕、标题、字体和文字运动能力请求 |

`display_text` 先按 Unicode NFC 规范化，再以 Unicode 码点从 0 开始计算强调范围；不得按 UTF-8 字节或 UTF-16 代码单元计数。每个强调范围必须落在规范化文本内，且同一角色范围不得重叠。能力请求必须由至少一个文字项目引用，未引用请求验证失败。

### 9.5 `planning-conflict`

写入者：最早发现冲突的专业责任。

输入：

- `conflict_context -> 包含各冲突方决定或要求的正式产物 [1..n]`
- `evidence_package -> evidence-package [0..1]`

每个 `decision_id` 或 `requirement_id` 的拥有产物必须恰好出现一次。仅引用用户要求的冲突可以不输入证据包；引用素材事实的冲突必须输入唯一证据包。

`ConflictParty`：

| 字段 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `party_kind` | 枚举 | 是 | `decision`、`requirement`、`pending_business_decision` |
| `decision_id` | `Uuid` | 条件 | 仅 `decision` 时出现 |
| `requirement_id` | `Uuid` | 条件 | 仅 `requirement` 时出现 |
| `description` | `NonEmptyText` | 是 | 描述该方要求或待决定事实 |

| `data` 字段 | 类型 | 必需 |
|---|---|---|
| `parties` | `array<ConflictParty>` | 是，至少两项 |
| `conflict_kind` | 枚举 | 是：`same_domain`、`cross_domain`、`hard_requirement`、`missing_business_decision` |
| `description` | `NonEmptyText` | 是 |
| `evidence_ref_ids` | `array<Uuid>` | 是，仅要求之间的逻辑冲突允许为空；涉及素材事实时至少一项 |
| `candidate_resolutions` | `array<DecisionAlternative>` | 是，至少一项 |

`planning-conflict` 只用于无法在当前责任域内诚实解决、必须先选择方案的冲突。可在现有证据下保留多个非阻断备选时，应写入 `DecisionRecord.alternatives`，不创建冲突和阻断。

冲突阻断责任方由代码按下表确定，不接受模型提供的自由责任方：

| `conflict_kind` | 确定责任方 |
|---|---|
| `missing_business_decision` | `user` |
| `hard_requirement` | 冲突方包含两个不可同时满足的用户硬约束时为 `user`；否则为最早违反硬约束的专业决定所有者 |
| `same_domain` | 该领域唯一 `ResponsibilityOwner` |
| `cross_domain` | 若任一方是用户硬约束则为 `user`；否则为 `blueprint` |

`planning-conflict-resolution` 写入者：审核与反馈服务。它只记录被选择的解决方向，不保存后续任务状态或输出结果。

输入：

- `planning_conflict -> planning-conflict [1]`
- `user_resolution_intake -> project-intake [0..1]`，仅用户补充业务事实或约束时非空

`planning-conflict-resolution.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `selected_alternative_id` | `Uuid` | 是 |
| `user_defined_alternative` | `DecisionAlternative` | 条件，用户选择不在原候选中时出现且标识必须等于所选标识 |
| `resolved_by` | `ResponsibilityOwner` | 是 |

输入角色已经唯一绑定冲突产物，因此 `data` 不重复保存其产物标识。选择原冲突候选时省略 `user_defined_alternative`；只有 `resolved_by=user` 且存在用户解决输入时才能新增候选。新版专业计划或蓝图把本解决产物作为直接输入，运行结果和是否解除阻断由 `blocker-resolution` 表达。

## 10. 蓝图与预览合同

### 10.1 `edit-blueprint`

写入者：蓝图统筹责任。

输入：

- `project_intake -> project-intake [1]`
- `evidence_package -> evidence-package [1]`
- `content_edit_plan -> content-edit-plan [1]`
- `audio_rhythm_plan -> audio-rhythm-plan [1]`
- `visual_design_plan -> visual-design-plan [1]`
- `typography_plan -> typography-plan [1]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`
- `predecessor_blueprint -> edit-blueprint [0..1]`，存在时必须等于公共外层 `predecessor_artifact_id`

`BlueprintSequence`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `blueprint_sequence_id` | `Uuid` | 是 |
| `content_sequence_id` | `Uuid` | 是 |
| `target_range` | `FrameInterval` | 是 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且指向决定该结构段落范围和观众状态的上游或蓝图决定 |

`BlueprintTimelineItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `timeline_item_id` | `Uuid` | 是 |
| `selection_id` | `Uuid` | 是 |
| `target_range` | `FrameInterval` | 是 |
| `video_track_role` | `TrackRole` | 是，只允许视频或图形轨道角色 |
| `audio_track_role` | `TrackRole` | 条件，所引源素材的内嵌声音进入时间线时出现且只允许声音轨道角色 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且包含选择、位置和裁切所依据的决定 |

`BlueprintAudioItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `blueprint_audio_item_id` | `Uuid` | 是 |
| `source_range` | `SourceTimeRange` | 是 |
| `target_range` | `FrameInterval` | 是 |
| `track_role` | `TrackRole` | 是，只允许声音轨道角色 |
| `audio_section_id` | `Uuid` | 是，指向声音计划中覆盖该目标范围的声音段落 |
| `audio_cue_id` | `Uuid` | 条件，存在具体声音衔接或重音时出现并指向声音提示 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且指向声音来源、位置和关系决定 |

`BlueprintTextItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `blueprint_text_item_id` | `Uuid` | 是 |
| `typography_item_id` | `Uuid` | 是 |
| `target_range` | `FrameInterval` | 是 |
| `track_role` | `TrackRole` | 是，只允许 `subtitle`、`title` 或 `graphics` |
| `decision_ids` | `array<Uuid>` | 是，至少一项且指向文字内容、位置和时机决定 |

`BlueprintVisualItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `blueprint_visual_item_id` | `Uuid` | 是 |
| `visual_treatment_id` | `Uuid` | 是 |
| `target_timeline_item_ids` | `array<Uuid>` | 条件，处理已有画面时间线项目时出现，至少一项且全部指向本蓝图 `timeline_items` |
| `target_range` | `FrameInterval` | 是 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且指向该视觉处理及其目标范围决定 |

`edit-blueprint.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `title` | `NonEmptyText` | 是 |
| `deliverable_id` | `Uuid` | 是 |
| `decisions` | `array<DecisionRecord>` | 是，至少一项且所有元素 `domain=blueprint`；项目项还可引用输入计划决定 |
| `sequences` | `array<BlueprintSequence>` | 是，至少一项 |
| `timeline_items` | `array<BlueprintTimelineItem>` | 是，纯声音或纯生成画面蓝图可以为空 |
| `audio_items` | `array<BlueprintAudioItem>` | 是，当前蓝图没有实际声音媒体时允许为空 |
| `text_items` | `array<BlueprintTextItem>` | 是，当前蓝图没有可见文字时允许为空 |
| `visual_items` | `array<BlueprintVisualItem>` | 是，当前蓝图没有额外视觉处理时允许为空 |

蓝图不得包含“选择合适模板”“看情况裁切”等不可验证占位。
所有蓝图 `FrameInterval` 都使用顶层 `deliverable_id` 对应帧率和零点，不在每个项目中重复交付版本与帧率；同一轨道内不允许未声明的重叠，序列范围必须覆盖其所属时间线项目。
`BlueprintAudioItem` 只表示实际进入时间线的声音媒体，因此始终具有 `source_range`。规划静音由声音段落决定和目标范围内没有声音项目共同表达，不创建没有源媒体的占位声音项目。
纯生成动态图形或不依附源镜头的版式处理省略 `target_timeline_item_ids`；其他视觉处理必须出现该字段。条件不成立时不写空数组。
蓝图不保存活动阻断、锁或“当前是否通过”等运行状态。编译器通过 `selection_id` 回读唯一 `Selection.source_locator`，通过 `content_sequence_id` 回读观众状态，通过 `typography_item_id` 回读显示文字，通过 `visual_treatment_id` 回读能力请求；蓝图不复制这些权威输入字段。预览规划必须读取对应直接输入计划取得完整 `CapabilityRequest`。

### 10.2 `preview-manifest`

写入者：预览规划责任。

输入：

- `edit_blueprint -> edit-blueprint [1]`
- `evidence_package -> evidence-package [1]`
- `visual_design_plan -> visual-design-plan [1]`，必须等于蓝图输入中的视觉计划
- `typography_plan -> typography-plan [1]`，必须等于蓝图输入中的文字计划
- `capability_registry -> capability-registry [0..1]`

能力目录尚未接入时，只能形成不依赖具体能力的结构级预览；`capability_bindings` 必须为空。

`ReviewAspect` 允许：

`content_selection`、`content_order`、`duration`、`cut_timing`、`audio_timing`、`audio_relationship`、`motion_timing`、`motion_direction`、`visual_appearance`、`typography_content`、`typography_appearance`、`color_appearance`。

`CapabilityBinding`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `capability_binding_id` | `Uuid` | 是 |
| `capability_request_id` | `Uuid` | 是，指向输入视觉或文字计划中的一个能力请求 |
| `capability_revision_id` | `Uuid` | 是 |
| `binding_use` | 枚举 | 是：`preview_only`、`production_allowed` |
| `parameter_set_id` | `Uuid` | 是，指向能力目录中的已验证参数集合 |
| `decision_id` | `Uuid` | 是，必须指向本预览清单 `decisions` 中的预览决定 |

`PreviewLimitation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `limitation_id` | `Uuid` | 是 |
| `reason_code` | 枚举 | 是：`capability_unavailable`、`intentionally_structural`、`not_in_review_scope`、`pending_user_choice` |
| `description` | `NonEmptyText` | 是，面向用户 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且指向受限制的蓝图或预览决定 |
| `capability_request_id` | `Uuid` | 条件，仅 `reason_code=capability_unavailable` 时出现 |
| `affected_aspects` | `array<ReviewAspect>` | 是，至少一项 |

`ReviewItem`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `review_item_id` | `Uuid` | 是 |
| `decision_ids` | `array<Uuid>` | 是，至少一项且全部存在于输入蓝图或本预览清单 |
| `question` | `NonEmptyText` | 是，面向用户 |
| `representation_level` | `RepresentationLevel` | 是 |
| `judgeable_aspects` | `array<ReviewAspect>` | 是，`missing` 时为空；其他呈现级别至少一项 |
| `not_judgeable_aspects` | `array<ReviewAspect>` | 是，当前事项不存在未呈现方面时允许为空；`missing` 时至少一项 |
| `capability_binding_ids` | `array<Uuid>` | 是，只能指向本预览清单绑定 |
| `limitation_ids` | `array<Uuid>` | 是，只能指向本预览清单限制；`missing` 时至少一项 |

同一方面不能同时出现在可判断和不可判断数组中。`representation_level=missing` 时 `judgeable_aspects` 必须为空且 `not_judgeable_aspects` 至少一项；其他呈现级别必须至少有一项 `judgeable_aspects`。两个数组都是预览规划已完整判断后的集合，空数组不表示尚未处理。

每个能力请求必须恰好满足以下一种情况：被至少一个 `CapabilityBinding` 绑定，或被至少一个 `reason_code=capability_unavailable` 的限制引用。能力不可用是否形成项目阻断由独立 `capability-gap` 和 `blocker` 记录表达，预览清单不保存 `blocker_id`。

呈现级别允许范围：

| 级别 | 可以声明的方面 |
|---|---|
| `structural` | 内容选择、顺序、时长、切点、基础音频时机、文字内容 |
| `representative` | 结构级方面，加声音关系、运动时机和方向；不得声明最终外观 |
| `production` | 真实呈现的全部方面 |
| `missing` | `judgeable_aspects` 必须为空 |

`preview-manifest.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `decisions` | `array<DecisionRecord>` | 是，所有元素 `domain=preview` |
| `review_items` | `array<ReviewItem>` | 是，必须覆盖本轮要求用户判断的全部决定 |
| `capability_bindings` | `array<CapabilityBinding>` | 是，预览不使用任何已校准制作能力时允许为空 |
| `limitations` | `array<PreviewLimitation>` | 是，已完整检查且没有需要披露的限制时允许为空 |

不存在全局“保真度足够”字段。审核包可以只批准实际可判断的事项。
能力逻辑身份和资源修订由 `capability_revision_id` 在唯一能力目录中解析，不在绑定中复制；编译器同时读取 `parameter_set_id` 取得该修订的确切合法参数。
预览时间线和渲染显示名由产物版本图及命名策略确定，不写入创意产物；`preview` 模式编译器必须强制生成时间码烧录，不能通过模型布尔字段关闭。
`review_items` 只收录本轮确实交给用户判断的事项，不重复收录仍被有效用户决定完整覆盖且本轮未变化的事项。蓝图方向认可必须接受其中全部非 `missing` 事项，因此不再保存会随既有接受范围变化的 `approval_required` 布尔值；`missing` 事项只用于披露，不能进入接受范围。

## 11. 制作能力合同

### 11.1 `capability-resource`

写入者：制作能力资源导入服务。

输入：`resource_file -> stored-file(file_kind=capability_resource) [1..n]`。

`capability-resource.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `capability_resource_id` | `Uuid` | 是，逻辑制作资源身份 |
| `capability_resource_revision_id` | `Uuid` | 是，不可变资源修订 |
| `display_name` | `NonEmptyText` | 是 |
| `resource_kind` | 枚举 | 是：`fusion`、`title`、`font`、`transition`、`digital_camera_motion`、`plugin`、`other` |
| `content_sha256` | `Sha256` | 是，对按输入文件产物标识排序后的文件指纹清单做规范化哈希 |

资源文件集合由 `resource_file` 输入角色唯一确定，不在 `data` 复制其标识。`content_sha256` 对按输入 `artifact_id` 排序后的 `stored-file.content_sha256` 清单做规范化哈希；资源导入、缓存和修订比较读取该值。

### 11.2 `capability-candidate-report`

写入者：制作能力证据服务。

输入：

- `capability_resource -> capability-resource [1]`
- `resolve_environment -> resolve-environment-report [1]`
- `test_evidence -> stored-file(file_kind=tool_log 或 render) [1..n]`

`CapabilityDependency`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `dependency_id` | `Uuid` | 是 |
| `dependency_kind` | 枚举 | 是：`resolve_version`、`resolve_edition`、`fusion_effect`、`plugin`、`font`、`external_media`、`operating_system`、`hardware` |
| `name` | `NonEmptyText` | 是 |
| `required_version` | `NonEmptyText` | 条件，该依赖存在版本下限或精确版本约束时出现 |
| `detected_version` | `NonEmptyText` | 条件，当前环境实际检测到该依赖时出现 |
| `result` | 枚举 | 是：`pass`、`fail` |

省略 `required_version` 表示只要求依赖存在；省略 `detected_version` 表示未检测到依赖，此时 `result` 必须为 `fail`。`result=pass` 时必须出现检测版本，并在存在版本约束时满足该约束。

`CapabilityTestResult`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `test_id` | `Uuid` | 是 |
| `test_kind` | 枚举 | 是：`dependency`、`parameter_probe`、`minimum_render`、`boundary`、`negative` |
| `result` | 枚举 | 是：`pass`、`fail` |
| `raw_log_artifact_id` | `Uuid` | 是，指向 `stored-file(file_kind=tool_log)` |
| `render_artifact_id` | `Uuid` | 条件，测试发生试渲染时出现并指向直接输入的 `stored-file(file_kind=render)` |

`capability-candidate-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `dependencies` | `array<CapabilityDependency>` | 是，资源经检查不依赖任何外部组件时允许为空 |
| `test_results` | `array<CapabilityTestResult>` | 是，至少一项 |

能力资源身份、资源修订、类型、内容指纹和环境均从唯一直接输入解析；候选报告不复制这些字段。制作能力证据服务写入依赖与测试结果，能力校准和技术验证读取。

### 11.3 `capability-registry`

写入者：能力校准责任。

输入：

- `candidate_report -> capability-candidate-report [1..n]`
- `parameter_set_file -> stored-file(file_kind=capability_parameter_set, media_type=json) [0..n]`

`CapabilityParameterSet`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `parameter_set_id` | `Uuid` | 是 |
| `capability_revision_id` | `Uuid` | 是 |
| `parameter_schema_id` | `NonEmptyText` | 是，必须来自结构规范登记表 |
| `parameter_schema_version` | `SemVer` | 是 |
| `parameter_file_artifact_id` | `Uuid` | 是，指向 `stored-file(file_kind=capability_parameter_set, media_type=json)` |
| `validation_id` | `Uuid` | 是，必须证明参数文件通过上述结构版本 |

`KnownCapabilityFailure`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `known_failure_id` | `Uuid` | 是 |
| `failure_code` | `NonEmptyText` | 是，在能力修订内唯一 |
| `trigger_condition` | `NonEmptyText` | 是 |
| `observed_result` | `NonEmptyText` | 是 |
| `candidate_report_id` | `Uuid` | 是，指向输入能力候选报告 |
| `test_ids` | `array<Uuid>` | 是，至少一项且指向该报告测试结果 |

`CapabilityEntry`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `capability_id` | `Uuid` | 是 |
| `capability_revision_id` | `Uuid` | 是 |
| `capability_resource_revision_id` | `Uuid` | 是 |
| `capability_kind` | `CapabilityKind` | 是 |
| `functional_description` | `NonEmptyText` | 是 |
| `supported_representation_levels` | `array<RepresentationLevel>` | 是，不允许 `missing` |
| `parameter_set_ids` | `array<Uuid>` | 是，只能指向本目录 `parameter_sets` 中属于同一能力修订且已验证的集合 |
| `candidate_report_ids` | `array<Uuid>` | 是，至少一项且指向证明功能与安全边界的输入报告 |
| `known_failures` | `array<KnownCapabilityFailure>` | 是，完成负向和边界评测后没有登记失败边界时允许为空 |

`capability-registry.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `entries` | `array<CapabilityEntry>` | 是，当前输入报告没有任何通过校准的能力时允许为空 |
| `parameter_sets` | `array<CapabilityParameterSet>` | 是，没有任何能力通过参数结构验证时允许为空 |

能力参数仍需在真实资源接入后建立逐资源类型的结构规范。`CapabilityEntry.parameter_set_ids` 必须全部解析到同一目录的参数集合；没有确切参数结构和通过验证记录的集合不能被绑定或编译。
参数集合只保存不可变 `capability_revision_id`；逻辑能力身份由对应目录条目唯一解析，不在参数集合中复制。
`CapabilityParameterSet.parameter_file_artifact_id` 集合必须与 `parameter_set_file` 输入集合一致。`KnownCapabilityFailure.trigger_condition` 和 `observed_result` 只供人工审阅，不得由编译器解析成机器规则；需要自动阻止的条件必须写进对应参数结构、依赖约束或登记检查。
每个 `CapabilityEntry.candidate_report_ids` 指向的报告必须证明同一个 `capability_resource_revision_id`，并绑定同一个 Resolve 环境报告；目录不重复保存可由这些报告唯一解析的环境标识。

### 11.4 `capability-gap`

写入者：制作能力证据服务。专业计划只提出能力请求；本服务使用真实目录和候选报告确定是否存在可实现绑定。

输入：

- `capability_request_source -> visual-design-plan、typography-plan、edit-blueprint 或 finishing-plan [1]`
- `capability_registry -> capability-registry [1]`
- `supporting_candidate_report -> capability-candidate-report [0..n]`

| `data` 字段 | 类型 | 必需 |
|---|---|---|
| `capability_request_id` | `Uuid` | 是 |
| `required_representation_level` | `RepresentationLevel` | 是，不允许 `missing` |
| `considered_capability_revision_ids` | `array<Uuid>` | 是，记录实际比较过的目录能力修订；目录无同类能力时为空 |
| `candidate_report_ids` | `array<Uuid>` | 是，指向证明不满足条件的候选报告；目录完全无同类能力时为空 |
| `failure_reason` | `NonEmptyText` | 是 |

能力缺口是正式事实产物，不包含运行时 `blocker_id`。编排器根据预览所需呈现级别、用户硬约束和当前流程位置决定是否另建 `capability_missing` 阻断；允许结构级披露的非关键缺口可以进入审核包，但不得伪装成已呈现能力。
受影响决定由 `capability_request_id` 在唯一 `capability_request_source` 输入中反向解析，不保存可重算的决定标识数组。
静默替代在产品合同中一律禁止，因此不保存恒为 `true` 的字段。

## 12. 编译与 DaVinci 执行合同

### 12.1 `resolve-environment-report`

写入者：DaVinci 适配器，只读生成。

输入：`timeline_snapshot -> stored-file(file_kind=timeline_snapshot) [0..n]`。`timelines` 中每项必须与一个输入快照一一对应。

`ResolveTimelineSummary`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `timeline_id` | `Uuid` | 是 |
| `timeline_revision_id` | `Uuid` | 是 |
| `resolve_object_id` | `NonEmptyText` | 是 |
| `name` | `NonEmptyText` | 是 |
| `frame_rate` | `FrameRate` | 是 |
| `snapshot_artifact_id` | `Uuid` | 是，指向 `stored-file(file_kind=timeline_snapshot, media_type=json)` |

`InstalledDependency`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `dependency_kind` | 枚举 | 是：`plugin`、`font`、`fusion_effect`、`codec`、`hardware_driver`、`other` |
| `name` | `NonEmptyText` | 是 |
| `version` | `NonEmptyText` | 条件，当前环境能够可靠取得版本时出现 |

`SupportedOperationSchema`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `operation_schema_id` | `NonEmptyText` | 是 |
| `supported_versions` | `array<SemVer>` | 是，至少一项 |

`resolve-environment-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `resolve_version` | `NonEmptyText` | 是 |
| `resolve_edition` | 枚举 | 是：`free`、`studio` |
| `operating_system` | `NonEmptyText` | 是 |
| `database_id` | `NonEmptyText` | 是 |
| `resolve_project_id` | `NonEmptyText` | 是 |
| `project_fingerprint` | `Sha256` | 是 |
| `project_saved` | `boolean` | 是 |
| `timelines` | `array<ResolveTimelineSummary>` | 是，当前 Resolve 项目确实没有时间线时允许为空 |
| `supported_operation_schemas` | `array<SupportedOperationSchema>` | 是，全部来自当前适配器操作结构登记表 |
| `dependencies` | `array<InstalledDependency>` | 是，当前适配器没有检测到登记依赖时允许为空 |
| `output_root_writable` | `boolean` | 是 |
| `environment_sha256` | `Sha256` | 是 |

`environment_sha256` 对除自身外的 `data` 规范化 JSON 计算。时间线按 `timeline_revision_id`，支持结构按 `operation_schema_id`，依赖按 `dependency_kind + name + version（省略时为空串）` 排序；上述复合键在各自数组中必须唯一。时间线内容指纹从 `snapshot_artifact_id` 对应 `stored-file.content_sha256` 读取，不在摘要中复制；操作系统已有顶层权威字段，不再伪装成一项依赖。

### 12.2 `davinci-execution-plan`

写入者：确定性蓝图编译器。

所有模式输入：

- `project_intake -> project-intake [1]`
- `edit_blueprint -> edit-blueprint [1]`
- `resolve_environment -> resolve-environment-report [1]`
- `reconciliation_report -> resolve-reconciliation-report [0..1]`

模式专用输入：

- `preview`：
  - `preview_manifest -> preview-manifest [1]`
  - `parent_timeline_conformance -> timeline-conformance-report [0..1]`
- `production`：
  - `approved_blueprint_package -> blueprint-review-package [1]`
  - `approved_preview_manifest -> preview-manifest [1]`，必须等于上述审核包绑定的预览清单
  - `approved_blueprint_decision -> review-decision [1]`，动作必须为 `approve_blueprint_direction` 且绑定上述审核包
  - `parent_timeline_conformance -> timeline-conformance-report [1]`
- `delivery`：
  - `finishing_plan -> finishing-plan [1]`
  - `delivery_request_decision -> review-decision [1]`，动作必须为 `request_delivery`
  - `parent_timeline_conformance -> timeline-conformance-report [1]`

`DaVinciOperation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `operation_id` | `Uuid` | 是 |
| `operation_schema_id` | `NonEmptyText` | 是，必须出现在环境报告支持列表 |
| `operation_schema_version` | `SemVer` | 是，必须属于对应环境支持版本 |
| `idempotency_key` | `NonEmptyText` | 是，在计划内唯一 |
| `depends_on_operation_ids` | `array<Uuid>` | 是，不允许环 |
| `precondition_check_ids` | `array<NonEmptyText>` | 是，全部来自 DaVinci 操作检查登记表 |
| `expected_effect_check_ids` | `array<NonEmptyText>` | 是，全部来自 DaVinci 操作检查登记表 |
| `failure_policy` | 枚举 | 是：`stop`、`reconcile` |
| `parameters` | 由 `operation_schema_id` 选择的严格对象 | 是 |

`parameters` 不是自由 Map。每个操作类型必须在 `schemas/davinci-operations/` 具有独立结构规范后才能使用。当前仓库尚未完成 MCP 能力实测和操作结构登记，因此此联合类型尚未达到实施批准状态；编译器不得在此之前生成正式执行计划。
同一语义操作在安全重试或结果未知对账前后必须保持相同 `idempotency_key`；计划内容实际变化时必须生成新操作标识和新幂等键。

`RenderJob`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `render_job_id` | `Uuid` | 是 |
| `deliverable_id` | `Uuid` | 是 |
| `output_storage_object_id` | `Uuid` | 是 |
| `overwrite_policy` | 枚举 | 是：`fail_if_exists`、`create_new_version` |

`davinci-execution-plan.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `execution_mode` | 枚举 | 是：`preview`、`production`、`delivery` |
| `new_timeline_id` | `Uuid` | 是 |
| `new_timeline_name` | `NonEmptyText` | 是 |
| `operations` | `array<DaVinciOperation>` | 是，至少一项 |
| `render_jobs` | `array<RenderJob>` | 是，至少一项 |

当前三个执行模式都必须生成用户审核或交付文件，因此每个计划至少有一个渲染任务。所有渲染任务都以本计划 `new_timeline_id` 对应的执行后新时间线为源，时间线修订只有成功执行并登记真实对象后才存在，因此 `RenderJob` 不预填或复制源时间线修订。环境、父时间线、蓝图、预览清单、收尾计划和用户决定均由带角色输入唯一绑定，不在 `data` 复制。执行器写前从绑定环境读取 `database_id`、`resolve_project_id`、项目指纹和全部既有时间线，并断言当前环境仍一致、新时间线标识尚不存在、任何既有时间线都不被覆盖；计划不保存这些可由环境输入重建的副本。
普通计划不得输入对账报告。恢复计划必须输入一份 `overall_outcome=safe_to_resume` 或 `safe_to_retry` 的对账报告；该报告的 `execution_plan` 输入就是被恢复计划，不再另存恢复来源标识。恢复计划只包含报告证明可继续或可安全重试的操作；重试同一语义写操作时保留原幂等键，但创建新的操作和计划标识。

### 12.3 `mcp-execution-log`

写入者：DaVinci 适配器。

输入：

- `execution_plan -> davinci-execution-plan [1]`
- `resolve_environment -> resolve-environment-report [1]`
- `raw_tool_result -> stored-file(file_kind=tool_log) [0..n]`

`ToolCallResult`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `operation_id` | `Uuid` | 是 |
| `idempotency_key` | `NonEmptyText` | 是 |
| `started_at` | `Timestamp` | 条件，实际调用时出现 |
| `finished_at` | `Timestamp` | 条件，实际调用返回、失败或变成结果未知时出现 |
| `outcome` | 枚举 | 是：`confirmed_success`、`confirmed_failure`、`not_run`、`outcome_unknown` |
| `returned_object_ids` | `array<NonEmptyText>` | 条件，适配器实际返回至少一个真实 Resolve 对象标识时出现，至少一项 |
| `raw_result_artifact_id` | `Uuid` | 条件，实际调用时出现并指向 `stored-file(file_kind=tool_log)` |

`mcp-execution-log.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `tool_calls` | `array<ToolCallResult>` | 是，至少一项并按实际调用顺序 |

每个计划操作在 `tool_calls` 中恰好出现一次；尚未调用的尾部操作使用 `outcome=not_run`，不得省略。出现 `outcome_unknown` 后的所有后续操作必须为 `not_run`。
`not_run` 时省略两个时间字段和原始结果；其他结果必须都有开始时间、结束时间和原始结果。
`not_run` 时必须省略 `returned_object_ids`；其他结果没有返回对象时也省略。本日志只记录一次执行计划尝试；结果未知后的恢复或重试必须先生成对账报告和新的执行计划，不得把第二次写调用追加进旧日志。
计划和环境由直接输入唯一绑定。最后已确认安全操作以及项目是否保存，分别由验证器根据计划依赖、调用结果和登记的保存操作确定，不在日志中保存可重算摘要。

### 12.4 `resolve-reconciliation-report`

写入者：独立技术验证代码。DaVinci 适配器只提供只读环境报告和时间线快照。

输入：

- `execution_plan -> davinci-execution-plan [1]`
- `mcp_execution_log -> mcp-execution-log [1]`
- `resolve_environment_after -> resolve-environment-report [1]`
- `timeline_snapshot -> stored-file(file_kind=timeline_snapshot) [0..n]`

`ReconciledOperation`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `operation_id` | `Uuid` | 是，只能指向日志中 `outcome_unknown` 的操作 |
| `reconciled_outcome` | 枚举 | 是：`effect_confirmed`、`no_effect_confirmed`、`still_unknown`、`conflicting_effects` |
| `observed_object_ids` | `array<NonEmptyText>` | 是，对账只读观察到且与该操作副作用有关的真实 Resolve 对象标识 |
| `evidence_refs` | `array<ArtifactFieldRef>` | 是，至少一项且只指向本报告直接输入的环境报告或时间线快照 |

`resolve-reconciliation-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `operations` | `array<ReconciledOperation>` | 是，至少一项并覆盖日志中全部结果未知操作 |
| `overall_outcome` | 枚举 | 是：`safe_to_resume`、`safe_to_retry`、`still_unknown`、`manual_intervention_required` |
| `resume_from_operation_id` | `Uuid` | 条件，仅 `safe_to_resume` 时出现 |

存在 `still_unknown` 或 `conflicting_effects` 时不得返回安全重试或恢复。`safe_to_retry` 可重试的操作由全部 `reconciled_outcome=no_effect_confirmed` 的元素确定性取得，不另存标识数组。报告只证明实际副作用状态，不评价执行结果是否符合剪辑计划。

### 12.5 `compile-report`

写入者：DaVinci 操作责任。

输入：

- `execution_plan -> davinci-execution-plan [1]`
- `mcp_execution_log -> mcp-execution-log [1]`
- `render -> stored-file(file_kind=render) [0..n]`

`compile-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `created_timeline_revision_id` | `Uuid` | 条件，真实新时间线对象已经登记时出现 |
| `resume_candidate_operation_id` | `Uuid` | 条件，仅确认失败、前序副作用均已确认且存在安全继续点时出现 |
| `overall_outcome` | 枚举 | 是：`confirmed_success`、`confirmed_failure`、`outcome_unknown` |

`confirmed_success` 只表示计划步骤均确认执行，不表示真实时间线符合计划。
计划、日志和渲染集合由直接输入唯一绑定，不在 `data` 复制标识。`confirmed_success` 时必须出现 `created_timeline_revision_id` 且省略 `resume_candidate_operation_id`；`confirmed_failure` 时只有已经证明所有前序副作用且存在安全继续点，后者才允许出现；`outcome_unknown` 时省略两个条件字段。

### 12.6 `timeline-conformance-report`

写入者：独立技术验证代码。

输入：

- `execution_plan -> davinci-execution-plan [1]`
- `mcp_execution_log -> mcp-execution-log [1]`
- `compile_report -> compile-report [1]`
- `reconciliation_report -> resolve-reconciliation-report [0..1]`
- `resolve_environment_after -> resolve-environment-report [1]`
- `timeline_snapshot -> stored-file(file_kind=timeline_snapshot) [1]`
- `render -> stored-file(file_kind=render) [1..n]`

`ConformanceDifference`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `difference_id` | `Uuid` | 是 |
| `check_id` | `NonEmptyText` | 是 |
| `expected_ref` | `ArtifactFieldRef` | 是 |
| `actual_ref` | `ArtifactFieldRef` | 是，指向本报告直接输入的日志、环境、时间线快照或渲染 |
| `description` | `NonEmptyText` | 是 |

`timeline-conformance-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `checks` | `array<ValidationCheck>` | 是，至少一项 |
| `differences` | `array<ConformanceDifference>` | 是，完成全部适用检查且没有阻断差异时为空 |
| `result` | 枚举 | 是：`pass`、`fail` |

`differences` 只保存会使对应 `TIMELINE-*` 检查失败的阻断差异；非阻断测量保存在检查证据或专用测量报告，不在差异上重复保存严重级别。只有差异为空且所有适用检查通过，总结果才为 `pass`。
执行模式、计划、日志、编译汇总、时间线修订和渲染集合由直接输入唯一绑定，不在 `data` 复制。
本报告直接验证的执行日志不得仍含 `outcome_unknown`。若该日志是对账后的恢复或重试版本，它必须输入同一份 `resolve-reconciliation-report`，本符合性报告也必须输入该报告；仍未知的执行不能进入时间线符合性通过。

### 12.7 `compile-gap`

写入者：确定性蓝图编译器。它只描述编译前无法确定表达的缺口；执行后问题属于执行日志、对账或时间线符合性报告。

输入：

- `blocked_plan_source -> edit-blueprint、preview-manifest 或 finishing-plan [1]`
- `resolve_environment -> resolve-environment-report [1]`

| `data` 字段 | 类型 | 必需 |
|---|---|---|
| `execution_mode` | 执行模式枚举 | 是 |
| `affected_refs` | `array<ArtifactFieldRef>` | 是，至少一项且全部指向 `blocked_plan_source` 中无法编译的决定或确切字段 |
| `reason_kind` | 枚举 | 是：`operation_schema_missing`、`capability_binding_missing`、`environment_requirement_unmet` |
| `missing_operation_schema_id` | `NonEmptyText` | 条件，仅 `operation_schema_missing` 时出现 |
| `missing_capability_request_id` | `Uuid` | 条件，仅 `capability_binding_missing` 时出现 |
| `environment_mismatch_check_ids` | `array<NonEmptyText>` | 条件，仅 `environment_requirement_unmet` 时出现，至少一项且只能使用 Resolve 环境检查登记表中的检查编号 |

`reason_kind` 决定必须出现的唯一详情：三个种类分别使用 `missing_operation_schema_id`、`missing_capability_request_id`、`environment_mismatch_check_ids`，其他条件字段必须省略。修复责任方由代码固定映射为 `compiler`、`capability`、`environment_operator`，不保存可推导字段。`compile-gap` 不包含运行时 `blocker_id`；编排器另建 `compiler_unsupported`、`capability_missing` 或 `resolve_unavailable` 阻断。

## 13. 审核与反馈交接

本文件只登记交接关系，确切字段见反馈合同：

| 产物 | 写入者 | 主要消费者 |
|---|---|---|
| `review-anchor-map` | 审核服务代码 | 播放器、反馈定位和影响计算 |
| `blueprint-review-package` | 审核服务代码 | 用户蓝图审核 |
| `video-review-package` | 审核服务代码 | 用户视频审核 |
| `review-decision` | 项目接口 | 状态服务、锁和影响计算 |
| `raw-feedback` | 项目接口 | 反馈诊断 |
| `feedback-impact` | 影响计算服务代码 | 编排器 |
| `replan-request` | 影响计算服务 | 一个重规划种子对应的唯一责任方；同轮可有多份 |
| `review-return-route` | 影响计算服务 | 编排器和状态服务 |

## 14. 收尾与交付合同

### 14.1 `media-measurement-report`

写入者：独立技术验证代码。

输入：

- `candidate_media -> stored-file(file_kind=render 或 delivery_file) [1]`
- `timeline_conformance -> timeline-conformance-report [1]`
- `measurement_evidence -> stored-file(file_kind=validation_evidence 或 measurement_data) [1..n]`

`CandidateMeasurement`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `measurement_id` | `Uuid` | 是 |
| `timeline_interval` | `FrameInterval` | 是 |
| `measurement_kind` | 枚举 | 是：`integrated_loudness`、`short_term_loudness`、`true_peak`、`black_frame`、`freeze_frame`、`flash_frame`、`subtitle_out_of_bounds`、`gamut_excursion`、`clipping`、`color_space_tag`、`gamma_tag` |
| `number_value` | `number` | 条件，仅数值型测量出现 |
| `boolean_value` | `boolean` | 条件，仅布尔型测量出现 |
| `text_value` | `NonEmptyText` | 条件，仅标签型测量出现 |
| `unit` | 枚举 | 是：`lufs`、`dbtp`、`boolean`、`ratio`、`text` |
| `evidence_refs` | `array<ArtifactFieldRef>` | 是，至少一项且只指向本报告直接输入的候选媒体或测量证据 |

每项测量只能出现与种类匹配的一个值字段：响度使用 `number_value/lufs`，真峰值使用 `number_value/dbtp`，黑帧、静帧、闪帧、字幕越界和削波使用 `boolean_value/boolean`，色域超限使用 `number_value/ratio`，色彩空间与伽马标签使用 `text_value/text`。

`media-measurement-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `measurements` | `array<CandidateMeasurement>` | 是，至少一项且覆盖当前候选所有适用检查所需测量 |

被测媒体由唯一 `candidate_media` 输入绑定；时间线修订、帧率和时间码方式由 `timeline_conformance` 输入唯一解析，每项只保存该时间线内的 `timeline_interval`。交付质检按每份测量报告的输入角色把它与实际文件配对。

### 14.2 `finishing-plan`

写入者：收尾规划责任。

输入：

- `project_intake -> project-intake [1]`
- `delivery_request_decision -> review-decision [1]`，动作必须为 `request_delivery`
- `source_video_review_package -> video-review-package [1]`，必须等于上述决定绑定的审核包
- `evidence_package -> evidence-package [1]`
- `edit_blueprint -> edit-blueprint [1]`
- `production_conformance -> timeline-conformance-report [1]`
- `candidate_measurements -> media-measurement-report [1..n]`
- `replan_request -> replan-request [0..n]`
- `planning_conflict_resolution -> planning-conflict-resolution [0..n]`

`FinishingDecision` 使用 `DecisionRecord`，其 `domain` 必须为 `finishing`。

`FinishingAction`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `finishing_action_id` | `Uuid` | 是 |
| `action_kind` | 枚举 | 是：`dialogue_mix`、`music_mix`、`natural_sound_mix`、`sound_effect_mix`、`noise_reduction`、`equalization`、`dynamics`、`shot_correction`、`shot_match`、`creative_grade`、`subtitle_finalize`、`title_finalize`、`render_setup` |
| `target_scope_refs` | `array<ScopeRef>` | 是，至少一项 |
| `intent` | `NonEmptyText` | 是 |
| `capability_request_id` | `Uuid` | 条件，需要制作能力时出现并指向本计划 `capability_requests` |
| `decision_id` | `Uuid` | 是，必须指向本计划 `decisions` |

`finishing-plan.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `decisions` | `array<DecisionRecord>` | 是，至少一项 |
| `target_deliverable_ids` | `array<Uuid>` | 是，至少一项且全部指向输入快照的目标交付版本 |
| `actions` | `array<FinishingAction>` | 是，至少一项；无创意收尾变化时仍需明确 `render_setup` |
| `capability_requests` | `array<CapabilityRequest>` | 是，只包含收尾阶段新增的能力请求 |
| `creative_exception_decision_ids` | `array<Uuid>` | 是，只能指向 `decisions` 中允许偏离技术默认但不绕过硬门的决定 |

收尾计划不得改变内容结构；发现结构根因时产生反馈影响候选。
出现 `FinishingAction.capability_request_id` 时必须解析到本计划能力请求且由至少一个动作引用；动作可由基础 Resolve 能力确定表达时省略。
因为本计划只能由 `request_delivery` 启动，全部 `target_deliverable_ids` 对应输入版本都必须已经具有 `delivery_profile_id` 和 `subtitle_mode`；编译器与交付验证从配置登记表解析具体编码、声音和色彩参数。

### 14.3 `delivery-qc-report`

写入者：独立技术验证代码。

输入：

- `project_intake -> project-intake [1]`
- `finishing_plan -> finishing-plan [1]`
- `execution_plan -> davinci-execution-plan [1]`
- `timeline_conformance -> timeline-conformance-report [1]`
- `delivery_file -> stored-file(file_kind=delivery_file) [1..n]`
- `media_measurement -> media-measurement-report [1..n]`

`DeliverableCheckResult`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `deliverable_id` | `Uuid` | 是 |
| `output_artifact_id` | `Uuid` | 是 |
| `checks` | `array<ValidationCheck>` | 是，至少一项 |

`delivery-qc-report.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `deliverable_results` | `array<DeliverableCheckResult>` | 是，至少一项并覆盖全部目标交付版本 |

专业或审美例外不写成技术质检通过；它们由用户决定和专业风险观察记录。
每个 `DeliverableCheckResult.output_artifact_id` 必须指向一个输入 `delivery_file`，目标交付版本不得重复或遗漏。
每个输入交付文件必须恰好有一份 `media-measurement-report`，且该测量报告的唯一 `candidate_media` 输入就是该文件；嵌入检查的 `evidence_refs` 只能指向本报告直接输入的交付文件、测量报告、时间线符合性报告或其原始测量文件。
收尾计划、执行计划和时间线符合性报告由直接输入绑定，不在 `data` 复制标识。逐版本和总通过结果都由适用 `checks` 是否全部为 `pass` 确定性计算；`G04` 直接读取检查项，不保存重复汇总字段。

### 14.4 `delivery-manifest`

写入者：发布流程。只有交付技术质检通过，且不存在未被有效用户决定覆盖的 `content_bearing` 或 `undetermined` 差异时创建。

输入：

- `project_intake -> project-intake [1]`
- `edit_blueprint -> edit-blueprint [1]`
- `timeline_conformance -> timeline-conformance-report [1]`
- `delivery_qc_report -> delivery-qc-report [1]`
- `delivery_request_decision -> review-decision [1]`
- `final_video_review_package -> video-review-package [1]`
- `delivery_file -> stored-file(file_kind=delivery_file) [1..n]`

`DeliveredFile`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `deliverable_id` | `Uuid` | 是 |
| `file_artifact_id` | `Uuid` | 是，指向 `stored-file(file_kind=delivery_file)` |

`delivery-manifest.data`：

| 字段 | 类型 | 必需 |
|---|---|---|
| `delivered_files` | `array<DeliveredFile>` | 是，至少一项 |

`delivered_files` 必须与输入交付文件和通过的 `delivery-qc-report` 一一对应；`file_artifact_id` 建立交付目标与实际文件的唯一映射。文件指纹从对应 `stored-file` 读取，母版关系从输入快照读取，不在清单中复制。蓝图、真实时间线、执行计划、原始日志、质检、最终审核包和要求交付决定通过本清单直接输入及 `timeline-conformance-report`、`delivery-qc-report` 的输入链唯一回溯。
输入快照必须包含全部 `delivered_files.deliverable_id`。所有直接和传递输入必须属于同一项目、分支与版本链；最终审核包必须绑定要求交付决定实际接受的候选。

## 15. 正式产物类型登记

### 15.1 类型、写入者与根字段责任

“写入组件”负责构造并持久化正式对象；“字段责任”用于反馈路由，表示谁有权创建替代版本。两者可以不同，例如项目接口代用户保存审核决定，但无权改写用户决定。

| `artifact_type` | 规范章节 | 写入组件 | 根字段 `ResponsibilityOwner` |
|---|---|---|---|
| `stored-file` | 4.1 | 产出文件的服务与产物存储 | 对应 `producer-run.responsibility_owner` |
| `project-intake` | 6.1 | 项目接口 | `project_intake` |
| `technical-preflight-report` | 7.1 | 媒体证据服务 | `media_evidence` |
| `evidence-package` | 7.2 | 媒体证据服务 | `media_evidence` |
| `evidence-gap-request` | 7.4 | 编排器保存专业任务输出 | 对应 `producer-run.responsibility_owner` |
| `evidence-gap-resolution` | 7.5 | 媒体证据服务 | `media_evidence` |
| `source-understanding` | 8.1 | 素材理解模型任务 | `source_understanding` |
| `source-index` | 8.2 | 素材理解模型任务 | `source_understanding` |
| `content-edit-plan` | 9.1 | 内容规划模型任务 | `content` |
| `audio-rhythm-plan` | 9.2 | 声音节奏模型任务 | `audio` |
| `visual-design-plan` | 9.3 | 视觉设计模型任务 | `visual` |
| `typography-plan` | 9.4 | 字幕版式模型任务 | `typography` |
| `planning-conflict` | 9.5 | 编排器保存最早发现冲突的专业任务输出 | 对应 `producer-run.responsibility_owner` |
| `planning-conflict-resolution` | 9.5 | 审核与反馈服务 | `review_feedback`；`resolved_by` 记录实际选择者 |
| `edit-blueprint` | 10.1 | 蓝图统筹模型任务 | `blueprint` |
| `preview-manifest` | 10.2 | 预览规划任务 | `preview` |
| `capability-resource` | 11.1 | 制作能力资源导入服务 | `capability` |
| `capability-candidate-report` | 11.2 | 制作能力证据服务 | `capability` |
| `capability-registry` | 11.3 | 能力校准任务 | `capability` |
| `capability-gap` | 11.4 | 制作能力证据服务 | `capability` |
| `resolve-environment-report` | 12.1 | DaVinci 适配器 | `davinci_adapter` |
| `davinci-execution-plan` | 12.2 | 确定性蓝图编译器 | `compiler` |
| `mcp-execution-log` | 12.3 | DaVinci 适配器 | `davinci_adapter` |
| `resolve-reconciliation-report` | 12.4 | 独立技术验证 | `technical_validation` |
| `compile-report` | 12.5 | DaVinci 适配器 | `davinci_adapter` |
| `timeline-conformance-report` | 12.6 | 独立技术验证 | `technical_validation` |
| `compile-gap` | 12.7 | 确定性蓝图编译器 | `compiler` |
| `media-measurement-report` | 14.1 | 独立技术验证 | `technical_validation` |
| `finishing-plan` | 14.2 | 收尾规划模型任务 | `finishing` |
| `delivery-qc-report` | 14.3 | 独立技术验证 | `technical_validation` |
| `delivery-manifest` | 14.4 | 发布流程 | `delivery_packaging` |
| `review-anchor-map` | 反馈合同 4.2 | 审核与反馈服务 | `review_feedback` |
| `blueprint-review-package` | 反馈合同 5.2 | 审核与反馈服务 | `review_feedback` |
| `video-review-package` | 反馈合同 5.3 | 审核与反馈服务 | `review_feedback` |
| `review-decision` | 反馈合同 6.1 | 项目接口 | `user` |
| `raw-feedback` | 反馈合同 7.1 | 项目接口 | `user` |
| `feedback-analysis` | 反馈合同 8.3 | 反馈分析模型任务 | `review_feedback` |
| `dependency-graph-snapshot` | 反馈合同 9.2 | 项目状态与依赖服务 | `review_feedback` |
| `feedback-impact` | 反馈合同 9.4 | 影响计算服务 | `review_feedback` |
| `lock-set` | 反馈合同 10.2 | 状态与审核服务 | `review_feedback` |
| `replan-request` | 反馈合同 11.1 | 影响计算服务 | `review_feedback` |
| `review-return-route` | 反馈合同 11.2 | 影响计算服务 | `review_feedback` |
| `professional-review-report` | 验证合同 5.2 | 独立专业风险审片任务 | `professional_review` |

未登记类型必须验证失败。类型名称转换不能依赖大小写猜测。

嵌入 `DecisionRecord` 的字段责任不继承外层猜测，而严格按 `domain` 映射：

| `DecisionDomain` | 唯一 `ResponsibilityOwner` |
|---|---|
| `content` | `content` |
| `audio` | `audio` |
| `visual` | `visual` |
| `typography` | `typography` |
| `blueprint` | `blueprint` |
| `preview` | `preview` |
| `finishing` | `finishing` |

### 15.2 可寻址嵌套对象登记

只有下表对象可以在 `ArtifactFieldRef.object_type` 中出现。键字段值转换成 `StableObjectKey` 后，在同一正式产物和同一 `object_type` 内必须唯一；未登记元素只能通过其最近的已登记父对象或产物根集合引用，不得使用数组数字下标。

| `artifact_type` | `object_type -> 键字段（字段类型）` |
|---|---|
| `project-intake` | `requirement -> requirement_id (Uuid)`；`project_asset -> asset_id (Uuid)`；`asset_group -> group_id (Uuid)`；`deliverable -> deliverable_id (Uuid)` |
| `technical-preflight-report` | `asset_preflight_result -> asset_id (Uuid)` |
| `evidence-package` | `evidence_ref -> evidence_ref_id (Uuid)`；`asset_evidence_coverage -> asset_id (Uuid)`；`proxy_mapping -> proxy_mapping_id (Uuid)`；`sync_alignment -> sync_alignment_id (Uuid)` |
| `source-understanding` | `evidence_statement -> statement_id (Uuid)`；`interpretation -> interpretation_id (Uuid)`；`temporal_unit -> unit_id (Uuid)`；`unknown_item -> unknown_id (Uuid)`；`asset_understanding -> asset_id (Uuid)`；`cross_asset_relation -> relation_id (Uuid)` |
| `source-index` | `source_index_entry -> unit_id (Uuid)`；`comparison_set -> comparison_set_id (Uuid)` |
| `content-edit-plan` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`content_sequence -> sequence_id (Uuid)`；`content_block -> content_block_id (Uuid)`；`selection -> selection_id (Uuid)` |
| `audio-rhythm-plan` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`music_candidate -> music_candidate_id (Uuid)`；`audio_section -> audio_section_id (Uuid)`；`audio_cue -> audio_cue_id (Uuid)` |
| `visual-design-plan` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`visual_treatment -> visual_treatment_id (Uuid)`；`capability_request -> capability_request_id (Uuid)` |
| `typography-plan` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`typography_item -> typography_item_id (Uuid)`；`capability_request -> capability_request_id (Uuid)` |
| `planning-conflict` | `decision_alternative -> alternative_id (Uuid)` |
| `edit-blueprint` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`blueprint_sequence -> blueprint_sequence_id (Uuid)`；`timeline_item -> timeline_item_id (Uuid)`；`blueprint_audio_item -> blueprint_audio_item_id (Uuid)`；`blueprint_text_item -> blueprint_text_item_id (Uuid)`；`blueprint_visual_item -> blueprint_visual_item_id (Uuid)` |
| `preview-manifest` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`capability_binding -> capability_binding_id (Uuid)`；`preview_limitation -> limitation_id (Uuid)`；`review_item -> review_item_id (Uuid)` |
| `capability-candidate-report` | `capability_dependency -> dependency_id (Uuid)`；`capability_test_result -> test_id (Uuid)` |
| `capability-registry` | `capability_parameter_set -> parameter_set_id (Uuid)`；`capability_entry -> capability_revision_id (Uuid)`；`known_capability_failure -> known_failure_id (Uuid)` |
| `resolve-environment-report` | `resolve_timeline_summary -> timeline_revision_id (Uuid)`；`supported_operation_schema -> operation_schema_id (NonEmptyText)` |
| `davinci-execution-plan` | `davinci_operation -> operation_id (Uuid)`；`render_job -> render_job_id (Uuid)` |
| `mcp-execution-log` | `tool_call_result -> operation_id (Uuid)` |
| `resolve-reconciliation-report` | `reconciled_operation -> operation_id (Uuid)` |
| `timeline-conformance-report` | `conformance_difference -> difference_id (Uuid)`；`validation_check -> check_id (NonEmptyText)` |
| `media-measurement-report` | `candidate_measurement -> measurement_id (Uuid)` |
| `finishing-plan` | `decision -> decision_id (Uuid)`；`decision_alternative -> alternative_id (Uuid)`；`finishing_action -> finishing_action_id (Uuid)`；`capability_request -> capability_request_id (Uuid)` |
| `delivery-qc-report` | `deliverable_check_result -> deliverable_id (Uuid)` |
| `delivery-manifest` | `delivered_file -> deliverable_id (Uuid)` |
| `review-anchor-map` | `review_anchor_segment -> anchor_segment_id (Uuid)` |
| `blueprint-review-package` | `review_difference -> difference_id (Uuid)` |
| `video-review-package` | `review_difference -> difference_id (Uuid)`；`known_limitation -> limitation_id (Uuid)` |
| `raw-feedback` | `review_marker -> marker_id (Uuid)` |
| `feedback-analysis` | `atomic_feedback -> atomic_feedback_id (Uuid)`；`anchor_candidate -> anchor_candidate_id (Uuid)`；`root_cause_candidate -> root_cause_candidate_id (Uuid)` |
| `dependency-graph-snapshot` | `dependency_edge -> edge_id (Uuid)` |
| `feedback-impact` | `replan_target_seed -> replan_target_id (Uuid)`；`acceptance_criterion -> criterion_id (Uuid)` |
| `lock-set` | `lock -> lock_id (Uuid)` |
| `professional-review-report` | `professional_review_observation -> observation_id (Uuid)` |

同名 `object_type` 在不同产物类型中允许使用相同解析规则。不存在嵌套对象的类型省略 `object_type` 和 `object_key`，使用根相对 `json_pointer` 引用其 `data` 字段。

### 15.3 字段所有权解析

影响计算按固定优先级取得唯一所有者：

1. 引用 `DecisionRecord` 或其备选时，按 `DecisionDomain` 表；
2. 引用 `review-decision` 或 `raw-feedback` 时为 `user`；
3. 引用动态写入类型 `stored-file`、`evidence-gap-request` 或 `planning-conflict` 时，读取其 `producer-run.responsibility_owner`；
4. 其他字段按 15.1 的根字段责任。

解析不到所有者、同一引用得到多个所有者、生产运行责任方与允许写入者不匹配，均是 `G02` 失败。模型输出中的自然语言领域标签不能覆盖本登记。

### 15.4 字段消费者登记

本节是字段准入审计表，不重新定义字段结构。表中 `类型.对象.{a,b}` 只是“本表覆盖这些已定义字段”的文档写法，不是运行时 JSON Pointer，也不能传给接口；运行时定位仍严格使用第 3.10 节的 `ArtifactFieldRef`。

登记规则：

- 同一行只合并具有相同业务目的的一组明确字段；
- “结构验证器读取”不能单独证明字段必要，表中还必须写出真实消费动作或不可替代审计动作；
- 条件字段只有事实存在时才消费；省略条件仍以原字段表为准；
- 若新增字段不能加入本节某一行并写清删除后的可观察失败，不得进入结构规范；
- 本节登记的是直接消费者，不把通过另一个产物间接获益的组件冒充直接消费者。

#### 15.4.1 公共类型与正式产物外层

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `FrameRate.{numerator,denominator}` | 产生所属对象的责任方 | 时间换算、编译和符合性验证代码计算精确帧率 | 无法无浮点误差地换算帧位置 |
| `SourceTimeRange.{media_revision_id,time_base_numerator,time_base_denominator,start_tick,end_tick_exclusive}` | 产生所属定位的责任方 | 证据访问定位源媒体；编译器裁切；失效计算定位物理修订 | 不能唯一取得源文件或精确裁切范围 |
| `AssetRevisionRef.media_revision_id` | 产生所属定位的责任方 | 证据访问和规划任务定位静态素材 | 图片或文档只能靠文件名猜测 |
| `SourceLocator.{kind,timed_range,static_asset}` | 产生所属定位的责任方 | 结构验证器选择变体；证据、规划和编译组件定位素材 | 时序媒体与静态素材地址产生歧义 |
| `FrameInterval.{start_frame,end_frame_exclusive}` | 产生所属局部范围的责任方 | 蓝图、审核映射、测量和差异组件在外层坐标中定位 | 不能确定左闭右开的实际帧区间 |
| `TimelineFrameRange.{timeline_id,timeline_revision_id,frame_rate,frame_interval,drop_frame}` | 产生真实时间线地址的服务 | 审核锚点、反馈、锁和符合性验证定位真实时间线 | 无法证明反馈或验证针对哪版时间线及怎样显示时间码 |
| `OutputFrameRange.{deliverable_id,frame_rate,frame_interval}` | 产生蓝图前目标范围的责任方 | 影响计算与编译器在尚无真实时间线时定位输出 | 目标交付版本和输出帧坐标无法唯一确定 |
| `ArtifactInputRef.{role,artifact_id}` | 正式产物存储按生产运行写入 | 结构验证器检查输入基数；下游按角色解析权威事实；版本图建立血缘 | 下游需要复制上游事实或依赖含义不明的产物集合 |
| `ArtifactFieldRef.{artifact_id,object_type,object_key,json_pointer}` | 产生引用的责任方 | 引用解析器、影响计算和验证器定位确切稳定字段 | 反馈与验证只能指向含糊产物或易漂移数组下标 |
| `ScopeRef.{kind,source_locator,output_range,timeline_range,artifact_field,review_item_id}` | 产生范围的责任方 | 锁、反馈、审核和重规划组件选择并定位范围变体 | 不能区分项目、源、蓝图输出、真实时间线、字段和审核事项范围 |
| `EvidenceRef.{evidence_ref_id,kind,source_locator,requirement_id,resource_artifact_id,producer_run_id,content_sha256}` | 媒体证据服务 | 专业任务读取客观证据；证据回链和验证器核对内容、范围和生产运行 | 专业结论无法回到确切原媒体、要求或派生证据 |
| `DecisionAlternative.{alternative_id,description,not_selected_reason}` | 对应专业责任或冲突解决责任 | 下游专业任务和用户审核比较实质备选；反馈服务稳定引用 | 备选无法跨版本定位，已选择方案无法解释取舍 |
| `DecisionRecord.{decision_id,domain,statement,rationale,scope_refs,evidence_ref_ids,requirement_ids,depends_on_decision_ids,uncertainty,alternatives}` | `domain` 对应唯一专业责任 | 蓝图、审核、专业审片和影响计算读取决定内容、范围、依据与依赖 | 无法稳定审核、解释或按决定依赖做局部失效 |
| `artifact.{artifact_id,artifact_type,schema_version}` | 产物存储 | 引用解析、联合结构验证和迁移选择身份与结构 | 产物不能唯一寻址或选择正确结构版本 |
| `artifact.{project_id,branch_id}` | 产物存储 | 项目状态、访问控制和引用验证执行项目与分支隔离 | 可能跨项目或跨分支误用产物 |
| `artifact.{created_at,predecessor_artifact_id}` | 产物存储 | 版本图和审计服务建立不可变前后关系 | 不能可靠排序、比较或从历史分支继续 |
| `artifact.producer_run_id` | 产物存储 | 审计、字段所有权和复现服务回链生产者版本 | 无法证明谁以何版本生成内容 |
| `artifact.inputs` | 产物存储 | 下游、结构验证和版本图按角色读取直接依赖 | 权威输入必须复制进 `data` 或无法验证血缘 |
| `artifact.data` | 对应类型唯一责任方 | 该类型登记的下游消费者执行具体业务 | 正式产物没有可消费结果 |
| `stored-file.data.{file_kind,storage_object_id}` | 产生文件的服务与存储 | 存储解析器定位只读对象；输入验证按文件种类限制角色 | 运行文件无法定位或可能被错误用途消费 |
| `stored-file.data.{media_type,mime_type,byte_length,content_sha256}` | 文件存储 | 播放、解析、完整性和缓存组件选择读取方式并核对内容 | 不能安全解码、下载、校验或缓存文件 |
| `stored-file.data.display_filename` | 文件存储按用户或发布输入 | 界面与下载服务显示用户可识别名称 | 需要显示名的附件或交付文件无法友好呈现 |

#### 15.4.2 运行、状态与阻断记录

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `producer-run.{producer_run_id,project_id,branch_id}` | 编排器 | 产物存储、审计与验证绑定确切运行和隔离范围 | 产物与运行无法唯一关联 |
| `producer-run.{producer_kind,producer_name,responsibility_owner,producer_revision,model_name,model_revision,workflow_version}` | 编排器 | 复现、字段所有权和技能发布审计选择确切生产环境 | 无法复现结果或唯一解析动态责任方 |
| `producer-run.input_artifact_ids` | 编排器 | 失败复现与验证服务核对实际读取输入 | 运行在产物生成前失败时无法知道实际输入 |
| `producer-run.{started_at,finished_at,status}` | 编排器 | 运维、任务恢复和审计判断运行生命周期 | 无法区分仍运行、终止或失败的生产尝试 |
| `producer-run.raw_log_artifact_id` | 编排器 | 复现和故障审计读取原始工作或工具日志 | 汇总结论无法回到原始运行事实 |
| `ValidationCheck.{check_id,result,message,evidence_refs}` | 独立验证器 | `G01`～`G07`、阻断路由和审计读取逐检查事实 | 只能得到无依据总结果，不能定位失败或复核证据 |
| `validation-record.{validation_id,subject_artifact_id,validator_run_id,contract_id,contract_version,result,checks,created_at}` | 独立验证服务 | 编排器决定产物能否消费；审计服务证明合同和检查版本 | 不能证明某一产物在何合同下通过哪些技术检查 |
| `project-branch-state.{project_id,branch_id,state_revision}` | 项目状态服务 | 项目接口执行隔离与乐观并发 | 并发更新可能覆盖或串错分支 |
| `project-branch-state.workflow_state` | 项目状态服务 | 编排器和界面选择当前允许动作 | 不能确定下一流程入口 |
| `project-branch-state.active_intake_artifact_id` | 项目状态服务 | 预检、编排和界面解析当前输入快照 | 后续任务可能读取旧素材或旧要求 |
| `project-branch-state.active_blocker_ids` | 项目状态服务 | 界面、恢复和任务调度冻结或展示阻断 | 阻断项目可能继续执行，或用户看不到解除对象 |
| `project-branch-state.pending_review_package_id` | 项目状态服务 | 界面打开确切待审包 | 用户可能审核错误版本 |
| `project-branch-state.active_review_return_route_id` | 项目状态服务 | 编排器按已计算路线重建并返回 | 多请求汇合后可能重新猜测审核目标 |
| `project-branch-state.updated_at` | 项目状态服务 | 界面与审计显示最后状态变更 | 无法向用户解释状态新旧 |
| `task-run.{task_run_id,project_id,branch_id,task_type}` | 编排器 | 调度、界面和审计唯一识别任务及类型 | 任务不能隔离、展示或选择执行器 |
| `task-run.{status,predecessor_task_run_id,producer_run_id}` | 编排器 | 调度器处理重试、对账、恢复和输出查询 | 可能把普通新任务误当重试或无法找到实际生产运行 |
| `task-run.input_artifact_ids` | 编排器 | 任务恢复与失败审计重建实际任务投影 | 失败任务无法复现 |
| `task-run.{created_at,started_at,finished_at}` | 编排器 | 调度和运维判断排队、运行和终态时间 | 无法区分未开始与长时间运行 |
| `task-run.{error_code,error_log_artifact_id}` | 编排器 | 阻断路由和故障界面定位确认失败 | 只能看到“失败”而不能确定恢复责任和原始错误 |
| `blocker.{blocker_id,project_id,branch_id,kind}` | 编排器 | 状态服务和界面唯一识别阻断及类型 | 无法冻结正确分支或选择解决合同 |
| `blocker.{source_state,subject_refs,owner,reason_code,explanation}` | 编排器 | 责任方、界面和失败路由定位原因与范围 | 不知道谁处理、哪里失败或为何失败 |
| `blocker.{required_resolution_type,resume_state}` | 编排器 | `G07` 和 `R07` 验证解决产物并恢复到安全入口 | 可能只改状态或从错误阶段重跑 |
| `blocker.{created_by_run_id,created_at}` | 编排器 | 审计与故障复现回链原失败运行 | 阻断无法回到原始事实 |
| `blocker-resolution.{resolution_id,blocker_id,result,resolution_artifact_ids,resolved_by_run_id,created_at}` | 对应解决责任方，状态服务验证后落库 | `G07` 证明原失败是否解除并决定是否恢复 | 无法区分已解决、未解决或凭什么解决 |

#### 15.4.3 项目输入、媒体和证据

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `Requirement.{requirement_id,original_text,strength,scope_refs}` | 项目接口按用户输入 | 全部专业规划、审核与锁服务读取原意、强度和作用范围 | 用户要求可能被改写、越权舍弃或无法局部追踪 |
| `Requirement.{source,source_asset_id,source_review_decision_id,supersedes_requirement_id}` | 项目接口 | 需求血缘、证据回链和失效计算定位来源与替代关系 | 无法证明要求来自哪里或旧要求是否仍有效 |
| `AssetRelation.{relation_type,target_asset_id,note}` | 项目接口按用户输入 | 媒体同步和素材理解使用明确配对或关系 | 系统只能猜测多机位、外录音或替代素材关系 |
| `ProjectAsset.{asset_id,media_revision_id,storage_object_id}` | 项目接口与媒体存储 | 预检、证据和失效计算绑定逻辑素材、物理修订和本地对象 | 文件替换、证据回链和精确失效无法成立 |
| `ProjectAsset.{original_filename,media_type,asset_role}` | 项目接口 | 界面显示；预检选择检查；规划与编译限制用途 | 可能把参考、音乐或文档误放进时间线 |
| `ProjectAsset.{group_ids,user_note,relations}` | 项目接口按用户输入 | 素材理解和内容规划读取用户组织、说明与关系 | 用户提供的排序上下文和素材解释丢失 |
| `AssetGroup.{group_id,name,note}` | 项目接口 | 界面和内容规划保留用户分组语义 | 分组引用无法解析或只剩无含义编号 |
| `DurationConstraint.{minimum_ms,target_ms,maximum_ms}` | 项目接口或专业规划责任 | 内容、蓝图、编译和验证限制合法时长 | 目标时长只能藏在自然语言中 |
| `DeliverableSpec.{deliverable_id,name,relationship_to_master,parent_deliverable_id}` | 项目接口 | 蓝图、发布和界面定位目标及母版关系 | 不能区分母版、派生版和独立创意分支 |
| `DeliverableSpec.{width,height,frame_rate,duration}` | 项目接口 | 蓝图坐标、编译和交付质检确定画幅、帧率和时长 | 预览和交付技术目标不确定 |
| `DeliverableSpec.{delivery_profile_id,subtitle_mode,language}` | 项目接口 | `request_delivery` 前置检查、编译与交付质检解析技术配置 | 交付时必须临时猜测编码、声音、色彩或字幕模式 |
| `DeliveryProfileDefinition.*` | 交付技术配置登记服务 | 项目接口验证配置存在；编译器生成渲染参数；质检选择编码、声音、色彩和响度检查；`G05` 比较实际配置字段 | 单一配置标识无法稳定解析，或配置变化不能准确分类 |
| `project-intake.data.{project_name,objective,audience,platforms,editorial_context}` | 项目接口 | 界面和专业任务理解项目委托 | 方案可能脱离用途、观众或用户剪辑思路 |
| `project-intake.data.{requirements,assets,asset_groups,deliverables}` | 项目接口 | 预检、证据、规划、编译、审核和交付读取有序业务集合 | 全链路缺少当前输入快照的权威对象 |
| `PreflightCheck.{check_id,result,error_code,error_message,raw_evidence_artifact_id}` | 媒体证据服务 | `G01`、阻断路由和界面判断确切失败检查及证据 | 无法实行“任一不可读立即停止” |
| `MediaProperties.*` | 媒体证据服务 | 证据范围验证、代理映射、帧换算和文件完整性审计 | 后续无法确定媒体边界、尺寸、音轨或指纹 |
| `AssetPreflightResult.{asset_id,checks,properties}` | 媒体证据服务 | `G01` 和证据准备把检查与输入素材一一对应 | 只能得到项目总结果，不能定位失败素材 |
| `technical-preflight-report.data.asset_results` | 媒体证据服务 | `G01` 完整覆盖当前快照并逐项判定 | 无法证明所有素材都经过适用检查 |
| `EvidencePreparationStatus.{evidence_kind,status,failure_reason}` | 媒体证据服务 | 编排器和专业任务判断哪类客观证据可读或需补取 | 可能把未生成证据误当可用 |
| `AssetEvidenceCoverage.{asset_id,evidence_statuses,proxy_mapping_id,sync_alignment_ids}` | 媒体证据服务 | 证据访问和覆盖验证按素材解析准备结果及可用映射 | 不能证明证据包覆盖全部素材或选择正确代理/同步 |
| `ProxyMapping.*` | 媒体证据服务 | 播放、分析和最终回链把代理范围还原到原片 | 代理切点可能无法精确回到交付原片 |
| `SyncAlignment.*` | 媒体证据服务 | 证据访问、内容和声音规划使用已验证的外录音或机位对齐 | 声画或多机位关系只能靠猜测 |
| `evidence-package.data.{evidence_refs,asset_coverage,proxy_mappings,sync_alignments}` | 媒体证据服务 | 专业任务、证据访问和覆盖验证取得完整客观证据入口 | 专业结论无法稳定回链或确认覆盖 |
| `EvidenceAccessHeader.{evidence_ref_id,source_locator,content_sha256}` | 媒体证据服务 | 调用方核对实际返回证据、范围和内容未被静默替换 | 访问服务可能返回错误范围而不被发现 |
| `TranscriptSegment.{source_range,text,speaker_label,language,evidence_ref_id}` | 媒体证据服务 | 素材理解、内容和字幕任务读取带范围文字 | 文本无法回到原声位置或可靠语言/说话人 |
| `FrameSample.{source_locator,evidence_ref_id}` | 媒体证据服务 | 连续素材理解和专业复查取得帧图及源位置 | 抽帧可能与错误素材或位置混淆 |
| `TimedMeasurement.*` | 媒体证据服务 | 声音、视觉和技术验证读取带单位客观测量 | 拍点、响度、运动或文字测量无法机器消费 |
| `EvidenceAccessLimitError.*` | 媒体证据服务 | 模型运行器拆分超限请求且不丢失覆盖 | 长范围请求可能被静默截断 |
| `GapSubject.{kind,decision_id,target_artifact_type,target_json_pointer}` | 提出缺口的专业责任 | 结构验证和编排器把缺口绑定现有决定或待写字段 | 泛化“理解不够”会错误阻断全项目 |
| `evidence-gap-request.data.{subjects,target_source,evidence_kind,context_before_ticks,context_after_ticks,existing_evidence_ref_ids,why_existing_evidence_fails,blocked_output_type,resolution_owner,blocking}` | 提出缺口的专业责任 | `R01`、媒体证据服务和阻断路由补取确切证据或请求用户 | 无法确定补什么、补哪里、谁处理及是否真阻断 |
| `evidence-gap-resolution.data.{outcome,new_evidence_ref_ids,unresolved_reason}` | 媒体证据服务 | `G07`、编排器和专业任务判断缺口是否可继续 | 不能证明缺口得到哪些新证据或为何仍不可用 |

#### 15.4.4 素材理解、专业规划、蓝图与预览

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `EvidenceBackedStatement.{statement_id,text,evidence_ref_ids}` | 素材理解责任 | 内容、视觉和风险审片读取可寻址事实及证据 | 素材事实只能变成不可定位摘要 |
| `ModalityObservation.{status,description,evidence_ref_ids,unavailable_reason}` | 素材理解责任 | 下游区分已观察、不适用和无法取得的画面、声音或运动 | 缺失模态可能被误当“没有内容” |
| `Interpretation.{interpretation_id,text,evidence_ref_ids,alternative_explanations,uncertainty}` | 素材理解责任 | 内容规划和审片读取解释、依据和歧义 | 模型解释会被误当客观事实 |
| `PotentialFunction.{kind,explanation}` | 素材理解责任 | 索引和内容规划按用途查找候选 | 只能按文件或关键词搜素材 |
| `TemporalUnit.*` | 素材理解责任 | 素材索引和专业规划读取连续范围、事实、解释、模态与用途 | 连续素材被降成无上下文抽帧或逐字稿 |
| `UnknownItem.{unknown_id,scope_refs,description}` | 素材理解责任 | 规划和审核披露非阻断未知；反馈可稳定定位 | 不确定性可能被模型静默填补 |
| `AssetUnderstanding.{asset_id,summary,summary_evidence_ref_ids,units,unknowns}` | 素材理解责任 | 索引、内容和风险审片取得逐素材完整理解 | 无法证明每份素材都被理解 |
| `CrossAssetRelation.*` | 素材理解责任 | 内容、视觉和声音规划比较替代、因果或声画关系 | 多素材只能孤立处理 |
| `source-understanding.data.{asset_understandings,cross_asset_relations}` | 素材理解责任 | 素材索引和全部专业规划取得正式理解 | 后续只能直接依赖原始证据或工作笔记 |
| `SourceIndexEntry.*` | 素材理解责任 | 检索器和内容规划定位候选单元、功能与裁切余量 | 长素材检索必须重复读取完整理解 |
| `ComparisonSet.*` | 素材理解责任 | 内容规划横向比较同一内容、动作、事件或用途 | 候选只能按单素材局部排序 |
| `source-index.data.{entries,comparison_sets}` | 素材理解责任 | 检索和内容规划读取轻量索引与比较集合 | 候选定位和横向比较退化 |
| `ContentSequence.*` | 内容规划责任 | 蓝图和声音规划读取结构目的、观众变化和时长 | 影片结构只能从自由文本猜测 |
| `ContentBlock.*` | 内容规划责任 | 精选、声音、视觉、文字和蓝图按稳定内容块协作 | 跨专业计划无法对齐同一内容单位 |
| `Selection.*` | 内容规划责任 | 蓝图选择源范围；视觉计划绑定处理；反馈定位选择决定 | 编译器不知道使用哪段素材或备选关系 |
| `content-edit-plan.data.{promise_decision_id,decisions,sequences,content_blocks,selections}` | 内容规划责任 | 声音、视觉、文字、蓝图和审核取得当前内容方案 | 下游无法形成同一叙事结构 |
| `MusicCandidate.*` | 声音节奏责任 | 蓝图和反馈读取已选或仍可启用的真实音乐范围及用途 | 音乐只能凭标签或无法稳定替换 |
| `AudioSection.*` | 声音节奏责任 | 蓝图、文字和收尾读取内容块的听觉主导关系 | 音乐、对白、环境和静音关系不确定 |
| `AudioCue.*` | 声音节奏责任 | 蓝图编排 J/L cut、声音桥、进出和重音时机 | 特殊声音关系只能埋在说明文字中 |
| `audio-rhythm-plan.data.{decisions,music_candidates,audio_sections,audio_cues}` | 声音节奏责任 | 视觉、文字、蓝图和收尾取得完整声音方案 | 声音节奏无法与内容和画面共同编排 |
| `VisualTreatment.*` | 视觉设计责任 | 蓝图和预览规划读取处理对象、功能、时机和能力请求 | 动效、运镜或转场位置与功能不确定 |
| `CapabilityRequest.*` | 创建请求的视觉、文字或收尾责任 | 能力证据服务、预览规划和编译器寻找真实实现 | 模板可能反向决定内容或被静默替代 |
| `visual-design-plan.data.{decisions,treatments,capability_requests,continuity_constraint_decision_ids}` | 视觉设计责任 | 文字、蓝图、预览和反馈取得视觉与连续性方案 | 画面处理和连续性无法统一 |
| `TextEmphasisSpan.*` | 字幕版式责任 | 字幕渲染和文字验证定位强调范围 | 强调只能靠解析自由文本 |
| `TypographyItem.*` | 字幕版式责任 | 蓝图、编译和反馈读取显示文字、来源、版式、字体与运动意图 | 屏幕文字内容、来源和时间关系不确定 |
| `typography-plan.data.{decisions,items,capability_requests}` | 字幕版式责任 | 蓝图、预览和编译取得文字方案 | 字幕、标题和版式无法进入统一时间线 |
| `ConflictParty.*` | 最早发现冲突的专业责任 | 冲突路由和解决界面展示不可同时满足的各方 | 冲突只能以模糊报错存在 |
| `planning-conflict.data.{parties,conflict_kind,description,evidence_ref_ids,candidate_resolutions}` | 最早发现冲突的专业责任 | 编排器选择责任方；用户或专业责任选择解决方向 | 无法区分跨域、硬约束或业务事实冲突 |
| `planning-conflict-resolution.data.{selected_alternative_id,user_defined_alternative,resolved_by}` | 审核与反馈服务 | 新专业计划、蓝图和阻断解决读取已选方向 | 冲突可能被重复解决或由错误主体代选 |
| `BlueprintSequence.*` | 蓝图统筹责任 | 编译、审核锚点和反馈定位结构段落 | 内容结构无法映射到目标帧 |
| `BlueprintTimelineItem.*` | 蓝图统筹责任 | 编译器创建画面项目；符合性验证逐项比较 | 源选择、目标范围和轨道不确定 |
| `BlueprintAudioItem.*` | 蓝图统筹责任 | 编译器创建真实声音项目；审核和验证定位 | 声音来源、范围和轨道不确定 |
| `BlueprintTextItem.*` | 蓝图统筹责任 | 编译器创建字幕或标题；审核和验证定位 | 可见文字无法确定性进入时间线 |
| `BlueprintVisualItem.*` | 蓝图统筹责任 | 预览规划、编译器和审核定位视觉处理及目标 | 动效或运镜无法绑定确切时间线对象 |
| `edit-blueprint.data.{title,deliverable_id,decisions,sequences,timeline_items,audio_items,text_items,visual_items}` | 蓝图统筹责任 | 预览规划、编译、审核和反馈使用同一目标时间线方案 | 各专业计划不能确定性汇合 |
| `CapabilityBinding.*` | 预览规划责任 | 编译器展开已校准能力；审核披露预览与制作用途 | 可能使用未验证模板或把预览实现静默升级 |
| `PreviewLimitation.*` | 预览规划责任 | 审核包和界面披露缺失原因及不可判断方面 | 用户可能把结构占位误认为最终效果 |
| `ReviewItem.*` | 预览规划责任 | 审核包、界面和用户决定确定本轮问题与可判断范围 | 用户接受范围无法绑定确切决定 |
| `preview-manifest.data.{decisions,review_items,capability_bindings,limitations}` | 预览规划责任 | 编译、审核和能力验证构造真实预览 | 预览无法说明呈现了什么及不能判断什么 |

#### 15.4.5 能力、执行、验证、收尾与交付

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `capability-resource.data.*` | 制作能力资源导入服务 | 能力证据、缓存和修订比较定位逻辑资源与不可变内容 | 资源更新或多文件资源无法稳定识别 |
| `CapabilityDependency.*` | 制作能力证据服务 | 能力校准和技术验证判断真实依赖是否满足 | 能力可能在缺插件、字体或版本时被误用 |
| `CapabilityTestResult.*` | 制作能力证据服务 | 能力校准和审计读取试渲染、边界及负向测试证据 | 能力声明无法回到真实测试 |
| `capability-candidate-report.data.{dependencies,test_results}` | 制作能力证据服务 | 能力校准和技术验证形成或拒绝目录条目 | 无法证明资源在当前环境真实可用 |
| `CapabilityParameterSet.*` | 能力校准责任 | 预览规划、编译和参数验证取得严格参数文件与结构版本 | 参数只能落入自由 Map |
| `KnownCapabilityFailure.*` | 能力校准责任 | 人工审阅和能力诊断查看已验证失败边界 | 已知失败会被重复踩中且无法回到测试 |
| `CapabilityEntry.*` | 能力校准责任 | 预览规划和编译器按功能、呈现级别和参数集合选择真实能力 | 不能区分逻辑能力、资源修订和可用参数 |
| `capability-registry.data.{entries,parameter_sets}` | 能力校准责任 | 预览、编译和能力缺口服务读取版本化目录 | 项目只能猜测模板或插件能力 |
| `capability-gap.data.*` | 制作能力证据服务 | 编排器和审核包决定阻断或诚实披露 | 缺失能力可能被静默替换 |
| `ResolveTimelineSummary.*` | DaVinci 适配器 | 编译器、写前保护和符合性验证定位真实时间线与快照 | 可能覆盖父时间线或无法对账真实对象 |
| `InstalledDependency.*` | DaVinci 适配器 | 能力和编译验证检查当前环境依赖 | 计划可能引用未安装依赖 |
| `SupportedOperationSchema.*` | DaVinci 适配器 | 编译器选择当前环境实际支持的操作结构版本 | 编译器可能生成适配器不能执行的操作 |
| `resolve-environment-report.data.*` | DaVinci 适配器 | 编译、执行、对账和验证固定数据库、项目、环境和输出能力 | 写入目标、环境漂移和安全边界无法证明 |
| `DaVinciOperation.*` | 确定性蓝图编译器 | DaVinci 操作责任逐项执行；符合性验证核对顺序、参数和预期 | 执行器需要重新作创意或使用自由工具参数 |
| `RenderJob.{render_job_id,deliverable_id,output_storage_object_id,overwrite_policy}` | 确定性蓝图编译器 | 适配器渲染本计划新时间线并安全写入目标对象 | 输出目标或覆盖策略不确定 |
| `davinci-execution-plan.data.{execution_mode,new_timeline_id,new_timeline_name,operations,render_jobs}` | 确定性蓝图编译器 | 执行器、适配器和符合性验证实施已确定方案 | 不能确定执行模式、新时间线和操作序列 |
| `ToolCallResult.*` | DaVinci 适配器 | `R02`、对账和符合性验证读取真实调用结果与原始证据 | 成功、失败、未执行和结果未知会混淆 |
| `mcp-execution-log.data.tool_calls` | DaVinci 适配器 | 操作责任汇总、对账和独立验证检查一次尝试 | 无法证明实际调用顺序和停止点 |
| `ReconciledOperation.*` | 独立技术验证 | `R03` 和恢复计划证明未知写入的真实副作用 | 结果未知操作可能被盲目重发 |
| `resolve-reconciliation-report.data.{operations,overall_outcome,resume_from_operation_id}` | 独立技术验证 | 编排器和编译器选择安全恢复、重试或人工介入 | 无法从结果未知安全继续 |
| `compile-report.data.{created_timeline_revision_id,resume_candidate_operation_id,overall_outcome}` | DaVinci 操作责任 | `R02` 汇总和符合性验证绑定真实新时间线与安全继续点 | 执行汇总与原始调用无法快速对账 |
| `ConformanceDifference.*` | 独立技术验证 | 阻断路由和故障界面定位计划与真实结果差异 | 时间线失败只能显示无定位总结果 |
| `timeline-conformance-report.data.{checks,differences,result}` | 独立技术验证 | `G03`、审核服务和交付链决定候选能否使用 | 工具成功会被误当时间线正确 |
| `compile-gap.data.*` | 确定性蓝图编译器 | 编排器按缺口种类路由编译器、能力或环境责任 | 无法表达的蓝图可能被静默降级 |
| `CandidateMeasurement.*` | 独立技术验证 | 交付质检和专业审片按局部范围读取客观声音、画面、字幕和标签测量 | 技术异常无法定位到候选时间 |
| `media-measurement-report.data.measurements` | 独立技术验证 | 收尾规划和交付质检取得每份候选的完整适用测量 | 收尾或交付验证必须重复测量或猜测 |
| `FinishingAction.*` | 收尾规划责任 | 交付模式编译器和反馈定位收尾动作、范围与意图 | 混音、调色或字幕收尾不能确定性执行 |
| `finishing-plan.data.{decisions,target_deliverable_ids,actions,capability_requests,creative_exception_decision_ids}` | 收尾规划责任 | 交付编译、专业审片和技术质检取得收尾与目标版本 | 收尾可能改变内容却无可追踪决定 |
| `DeliverableCheckResult.{deliverable_id,output_artifact_id,checks}` | 独立技术验证 | `G04` 和发布流程逐目标匹配文件与检查 | 项目总通过会掩盖单一交付版本失败 |
| `delivery-qc-report.data.deliverable_results` | 独立技术验证 | `G04`、`G05` 和发布流程判断全部目标是否可交付 | 未通过文件可能进入交付清单 |
| `DeliveredFile.{deliverable_id,file_artifact_id}` | 发布流程 | 下载、归档和审计把目标版本映射到实际文件 | 用户无法知道每个目标对应哪个文件 |
| `delivery-manifest.data.delivered_files` | 发布流程 | 交付界面、归档与审计取得实际交付集合 | 交付文件与目标、质检和版本链断开 |

#### 15.4.6 审核、反馈、影响与专业审片

| 对象或字段组 | 唯一写入者 | 直接消费者与消费动作 | 删除后的可观察失败 |
|---|---|---|---|
| `ReviewAnchorSegment.{anchor_segment_id,player_interval,timeline_interval,blueprint_object_refs,source_locators,review_item_ids}` | 审核服务代码 | 播放器和反馈分析把观看帧映射到真实时间线、蓝图、源素材和审核事项 | 用户时间码无法稳定定位到可修改对象 |
| `review-anchor-map.data.{player_frame_rate,player_rounding,segments}` | 审核服务代码 | 播放器、反馈定位和映射验证完成有理数换算与全覆盖 | 播放器帧与时间线帧可能错位 |
| `ReviewDifference.*` | 版本与审核服务代码 | 审核界面和 `G05` 展示实际差异并分类播放影响 | 用户不知道新版改变什么，交付路由可能绕过视频审核 |
| `KnownLimitation.*` | 审核服务代码 | 审核界面披露当前真实限制及来源 | 用户可能把缺失或代表实现误当最终实现 |
| `blueprint-review-package.data.differences` | 审核服务代码 | 用户蓝图审核比较父版与当前方向 | 用户无法识别本轮蓝图变化 |
| `video-review-package.data.{differences,known_limitations}` | 审核服务代码 | 用户视频审核比较版本并理解限制 | 用户可能在信息不完整时接受候选 |
| `review-session.{player_session_id,review_package_id,opened_at,closed_at}` | 项目接口与状态服务 | 审核决定验证用户实际打开的包；审计判断会话有效期 | 反馈可能绑定用户从未打开的版本 |
| `review-decision.data.{action,player_session_id,raw_text,accepted_review_item_ids,protected_scope_refs,requested_unlock_scope_refs}` | 项目接口按用户操作 | 状态、锁、反馈、交付和审核覆盖计算执行用户决定 | 系统可能替用户批准、错误解锁或错误启动交付 |
| `ReviewMarker.{marker_id,player_frame,note}` | 项目接口按用户操作 | 反馈分析定位用户标记及原话 | 播放器标记无法稳定回链 |
| `raw-feedback.data.{user_timecode_texts,markers}` | 项目接口 | 反馈分析保留用户原始定位写法 | 模型解析后无法复核用户原意 |
| `FeedbackSourceFragment.*` | 反馈分析模型任务 | 审计和反馈界面把原子问题回链原文、原音、附件或标记 | 原子反馈可能被模型改写且无法校对 |
| `AtomicFeedback.*` | 反馈分析模型任务 | 锚点、根因和验收条件生成读取独立问题与相互关系 | 多个问题会被混成一个不可验证修改任务 |
| `AnchorCandidate.*` | 反馈分析模型任务 | 影响计算验证并定位用户感知范围 | 模糊时间表达无法进入可计算范围 |
| `RootCauseCandidate.*` | 反馈分析模型任务 | 影响计算选择或建立比较分支并解析最早字段责任 | 模型只能给自由领域标签，代码无法局部路由 |
| `feedback-analysis.data.{atomic_feedback,anchor_candidates,root_cause_candidates,clarification_required,clarification_reason}` | 反馈分析模型任务 | `R04` 和影响计算决定澄清、比较或执行根因 | 无法区分可执行反馈与必须询问用户的歧义 |
| `DependencyEdge.*` | 项目状态与依赖服务代码 | 影响计算沿登记边求传播闭包 | 传播失效只能由模型任意扩大或缩小 |
| `dependency-graph-snapshot.data.{source_state_revision,edges}` | 项目状态与依赖服务代码 | 影响计算冻结特定状态修订的依赖关系 | 状态变化后可能用旧图错误重建 |
| `AcceptanceCriterion.*` | 影响计算服务代码 | 重规划责任、技术验证、专业审片和用户审核按类型验收 | 修改完成标准只能写成无法路由的自然语言 |
| `ReplanTargetSeed.{replan_target_id,target_refs}` | 影响计算服务代码 | 重规划请求和字段所有权解析确定一个最早目标 | 同轮多根因会被错误合并成单一领域 |
| `feedback-impact.data.*` | 影响计算服务代码 | 锁、重规划、回归和审核路线使用选中根因、失效、依赖、保护与验收事实 | 修改范围可能越界，未受影响区域无法保护 |
| `Lock.*` | 状态与审核服务 | 编排器、影响计算和回归验证保护已接受、硬约束或稳定范围 | 局部重规划可能覆盖用户已接受内容 |
| `lock-set.data.active_locks` | 状态与审核服务 | 审核包、影响计算和 `G06` 取得当前完整活动锁集 | 锁的新增、保留或移除无法确定 |
| `replan-request.data.{replan_target_id,allowed_change_scope_refs,must_preserve_scope_refs,requirement_ids,acceptance_criterion_ids,comparison_branch_id}` | 影响计算服务 | 由种子解析出的唯一专业责任执行有界修改 | 责任方可能重做全项目或忽略验收条件 |
| `RebuildTarget.invalidated_refs` | 影响计算服务代码 | 编排器和 `G06` 确定每个必须创建同类型后继的旧产物 | 不能证明全部失效产物已替代 |
| `review-return-route.data.{rebuild_targets,return_target}` | 影响计算服务代码 | 编排器重建；状态服务选择蓝图、视频或交付质检载体 | 多份请求完成后可能返回错误审核阶段 |
| `ProfessionalReviewObservation.*` | 独立专业风险审片模型任务 | 视频审核包和反馈诊断展示观察、证据、可选根因与建议 | 专业风险只能变成阻断分数或无证据评论 |
| `professional-review-report.data.observations` | 独立专业风险审片模型任务 | 视频审核包披露完整观看后发现的非阻断风险 | 用户在不知道已发现风险时审核候选 |

#### 15.4.7 完整性检查

进入结构规范实现前必须机械完成：

1. 从三个字段合同提取所有公共字段、`data` 字段和嵌套对象字段；
2. 验证每个字段恰好被本节一个明确字段组覆盖；`*` 仅允许覆盖原章节中已经封闭定义的对象全部字段；
3. 验证登记写入者与第 15.1 节、反馈合同和验证合同一致；
4. 验证每个消费者在架构文档中存在且确实执行表中动作；
5. 对每个字段执行删除测试，并用测试证明表中“删除后的可观察失败”；
6. 条件字段未出现时，验证消费者不会把省略解释成未知、失败或尚未运行；
7. 字段改名、拆分、合并或删除时，同一变更必须更新本节、Schema、测试和迁移说明。

## 16. 失效规则

影响计算以 `ArtifactInputRef`、`DecisionRecord.depends_on_decision_ids`、字段引用和时间范围为准：

- 媒体修订改变使所有引用该修订的证据、理解、决定和下游失效；
- 用户要求改变使引用该要求的决定和下游失效；
- 一个决定改变使依赖它的决定失效；
- 时间线项目时长改变使重叠范围和受时间位置传播影响的后续对象失效；
- 能力目录改变只影响引用该能力修订的绑定、执行和渲染；
- 执行参数改变不自动使创意决定失效；
- 编码或封装改变不自动使用户视频接受决定失效；
- 时间线、渲染或帧率改变使对应审核包和锚点映射失效。

任何扩大或缩小默认失效范围的结果必须写入反馈影响记录，并列出具体依赖边。

## 17. 技能集成边界

本轮不评审或修改 `.agents/skills`。未来技能接入必须满足：

- 只读取合同声明的正式输入；
- 只写入唯一责任域的正式产物；
- 不读写项目状态；
- 不运行共享媒体脚本；
- 不直接调用其他技能；
- 输出严格结构，不允许额外字段；
- 证据缺口必须绑定具体决定；
- 专业判断不能声明最终审美通过；
- 通过独立技能验证记录后才可进入生产。

技能当前正文与本合同的一致性将在单独阶段处理，不能用当前技能文本反向修改已经确认的产品边界。
