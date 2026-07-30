> **历史设计警告：** 本文件只用于迁移追溯，不定义当前输入、输出或职责。不得复制其中旧 Artifact 名、Map、字段、枚举、状态或跨技能职责；当前接口只以父级 `SKILL.md` 与 `固定公共字段类型.md` 为准。

<!-- Legacy design retained for migration reference. The active boundary is defined by the parent SKILL.md and canonical docs. -->

# Skill 设计：`video-blueprint-preview`

## 目录

- [1. 能力定义](#1-能力定义)
- [2. 触发条件](#2-触发条件)
- [3. 输入 Artifact](#3-输入-artifact)
- [4. 输出 Artifact](#4-输出-artifact)
- [5. 明确非职责](#5-明确非职责)
- [6. 必读 References 规划](#6-必读-references-规划)
- [7. 专家思考程序](#7-专家思考程序)
- [8. 模板缺失和失败策略](#8-模板缺失和失败策略)
- [9. 决策与拒绝账本](#9-决策与拒绝账本)
- [10. 停止与回退](#10-停止与回退)
- [11. 交接合同](#11-交接合同)
- [12. 评测任务](#12-评测任务)
- [13. 禁止机械化](#13-禁止机械化)

> 状态：设计稿。尚未创建正式 Skill。

## 1. 能力定义

该 Skill 把已经完成导演判断的 `editorial-blueprint`，翻译成用户能够在时间中真实判断的审批体验。

主要结果不是一张时间线图片，而是：

- DaVinci 中可打开、可播放、可定位的 Blueprint Cut；
- 带时间码、版本和预览保真度说明的 MP4；
- 已有能力可低成本实现时的真实模板效果；
- 复杂或尚未绑定能力的代表实现/明确占位；
- 少量真正需要的 Styleframe；
- 关键决定、已知限制、最强备选和版本差异。

该 Skill 是“可视化导演意图”的 Owner，不是第二个导演，也不是 Resolve 操作器。

## 2. 触发条件

- `editorial-blueprint.status=validated`；
- Blueprint 对应当前素材 revision；
- Blueprint 全局、sequence 和 Beat 字段完整；
- Registry capability summary 可读；
- 需要首次生成审批包、反馈只改变预览/视觉路线，或获批蓝图需要固化制作路线；
- 没有未解决的结构、镜头、声音意图冲突。

Blueprint 不完整时返回 Director，不在 Preview 内猜。

## 3. 输入 Artifact

### 3.1 必需

- `editorial-blueprint`；
- `material-knowledge-base` 的 source range 解析接口；
- `technical-preflight-report`；
- Registry metadata；
- 当前项目技术规格；
- 若为修改版，父 preview manifest、父 compile report 和 lock set。
- 若为制作固化，用户对目标审批包的批准记录及其 render fingerprint。

### 3.2 可选

- Moodboard、品牌规范和参考作品；
- 已验证的模板预览；
- 用户批准的历史 Styleframe；
- 制作成本或预览时限；
- 目标机器的 Resolve、插件和字体环境。

## 4. 输出 Artifact

- `blueprint-preview-manifest`；
- `template-match-ledger`；
- `styleframe-briefs` 与必要 Styleframe；
- `compile-request`；
- 消费 Compiler 产物后形成 `blueprint-approval-package`；
- `preview-diff`；
- 蓝图获批后按需输出 `production-manifest`。

它不直接写 Resolve Plan，不执行 MCP。

## 5. 明确非职责

- 不改变 sequence、Beat、source range 或切点；
- 不重新做 Selects；
- 不改音乐入口、声音 POV 或字幕信息策略；
- 不用模板反向决定故事；
- 不直接操作 DaVinci；
- 不解析用户反馈根因；
- 不因模板缺失静默换成不同语义；
- 不把时间线 PNG 设为主要批准载体。

## 6. 必读 References 规划

- `references/approval-experience.md`
- `references/preview-fidelity.md`
- `references/functional-template-matching.md`
- `references/attention-layout-and-motion.md`
- `references/styleframe-animatic-production-board.md`
- `references/subtitle-preview.md`
- `references/approval-package-contract.md`
- `references/failure-patterns.md`
- `references/evaluation-cases.md`

## 7. 专家思考程序

### Phase 0：Blueprint 可视化门禁

逐 Beat 验证：

- source range 存在且可回链；
- 片段、切点和允许微调范围明确；
- 观众注意力目标明确；
- 字幕/图形内容明确；
- effect intent 有功能、时机、强度和限制；
- transition 与 camera move 分开；
- 音乐、声音、静默和同步关系明确；
- 最低预览保真度明确；
- lock set 无冲突。

发现缺失时创建 `preview-blocker`：

- 缺什么；
- 为什么无法视觉化；
- 应由 Director 还是 Registry 维护者解决；
- 哪些 Beat 不受影响。

不得自行补写导演意图。

### Phase 1：识别用户真正需要批准的决定

不是每个 Beat 都需要相同制作成本。先列 `approval decision inventory`：

- 结构与顺序；
- 镜头和切点；
- 动作持续和地理；
- 音乐/声音关系；
- 字幕密度与位置；
- 构图、重构和版式；
- 具体动效运动；
- 视觉风格；
- 品牌；
- 版本差异。

对每项判断“如果只给静态图，用户会不会误判”。涉及以下内容必须用可播放预览：

- 动作与切点；
- 音乐、音效和静默；
- 动效进入、持续和退出；
- 字幕阅读时序；
- 转场；
- camera move；
- 节奏和认知负担。

Styleframe 只回答视觉语言、构图、材质、字体、颜色和最终外观，不能回答时间。

### Phase 2：选择预览保真度

#### 2.1 `structural`

适用：

- 用户主要判断结构、镜头、切点或声音；
- 效果不影响理解；
- 最终视觉路线已经批准；
- 高成本效果暂不值得制作。

必须真实：

- source range；
- 顺序；
- 切点；
- 核心声音；
- 文字内容和大致位置。

#### 2.2 `representative`

适用：

- 用户必须看到运动、版式或注意力关系；
- 最终模板尚未完成或绑定成本高；
- 简化动画可以忠实表达功能。

占位必须说明：

- 它代表什么最终行为；
- 不代表什么视觉细节；
- 进入、退出、时长、方向和强度；
- 用户此轮应该判断什么。

一个写着“此处加酷炫动效”的静态卡不是代表实现。

#### 2.3 `production`

适用：

- 已有验证通过的模板；
- 视觉风格本身是审批重点；
- 真实效果会改变可读性、注意力或节奏判断；
- 模板绑定和渲染成本可接受。

真实模板仍需标出版本和依赖，不能把市场预览当成项目内效果。

#### 2.4 保真度决策

按以下问题决定，不按统一比例：

- 这个视觉决定对批准有多关键；
- 低保真是否可能误导；
- 用户是否已经批准同类路线；
- Registry 是否有验证资源；
- 实现成本和渲染风险；
- 未来修改概率；
- 是否有语义等价的低成本表达。

每个 Beat 记录理由。

### Phase 3：Registry 功能匹配

当前阶段只设计合同，后续用户补充资源库后执行。

#### 3.1 硬门：叙事功能

候选必须满足 Blueprint 的：

- `orient / explain / compare / emphasize / transition / brand`；
- 注意力目标；
- 需要表达的关系；
- 进入/退出行为；
- 强度和禁用风格。

功能不匹配直接拒绝，视觉风格相似不能补救。

#### 3.2 硬门：技术适配

- 输入数量和类型；
- 时长和可伸缩性；
- 画幅、分辨率和帧率；
- Resolve 版本；
- 免费版/Studio；
- 字体、插件和依赖；
- 参数是否暴露；
- 是否有预览；
- 已验证状态；
- 渲染成本。

任何硬依赖缺失的资源不能被标为 production-ready。

#### 3.3 视觉与注意力

比较：

- Blueprint 视觉语言；
- 品牌；
- 字幕、UI、人物、产品和关键动作的空间冲突；
- 运动方向和视觉重心；
- 重复使用造成的干扰；
- 是否比内容更抢眼；
- 与相邻效果的密度；
- 横竖版重构。

#### 3.4 候选与拒绝账本

每个 effect intent 至少保存：

- 当前候选；
- 最强备选；
- 功能匹配理由；
- 技术匹配；
- 风格和注意力理由；
- 拒绝项；
- fallback；
- 预览保真度。

不使用无解释的相似度总分。

### Phase 4：字幕与版式预览

字幕预览必须使用真实或接近真实的：

- 字幕文本；
- 发声起止；
- 断行；
- 行数；
- 画幅和安全区；
- 说话人或重要声音标识；
- 与嘴部、产品、UI、画内标题和动作的关系；
- 进入/退出动画强度。

检查同一时刻观众是否需要同时：

- 阅读新字幕；
- 理解新画面；
- 看动作；
- 听新观点；
- 识别动效。

如果过载，Preview 只能报告并返回 Director 调整信息/Beat，不能擅自删文案或换镜头。

### Phase 5：Styleframe 决策

只在以下情况创建：

- 低保真运动无法表达最终视觉语言；
- 品牌、字体、颜色、材质和构图需要用户明确批准；
- 新的模板族会在全片重复；
- 关键数据/比较/解释版式需要锁定；
- 横竖版差异显著。

Styleframe brief 必须包含：

- 对应 Beat；
- 最终画幅；
- 观众注意力目标；
- 前景/背景/文字/主体层级；
- 品牌和可读性；
- 动画前后状态；
- 不应出现的风格；
- Registry 候选。

### Phase 6：生成 Preview Manifest

Manifest 必须让 Compiler 不需要创意判断即可施工：

- Timeline 版本和编译模式；
- 每个 Beat 的 source range、切点和声音；
- 具体 Registry ID 或占位 ID；
- 输入绑定；
- 明确参数；
- Styleframe/占位媒体；
- 字幕样式和位置；
- transition/camera move；
- 烧录时间码；
- 渲染规格；
- 自动验证断言；
- 预览限制。

Preview 不能写“选一个合适的 glitch”。如果 Blueprint 允许功能但 Registry 无候选，必须返回 gap。

### Phase 7：请求 Compiler 并验收

Compiler 返回后，Preview 不只检查“渲染成功”，还要逐项比较：

- source range；
- 顺序和切点；
- 音乐/声音；
- 字幕；
- Registry ID、版本和参数；
- 动效进出；
- Styleframe；
- 时间码和版本标识；
- 占位说明；
- 离线素材、字体、插件和渲染异常。

不一致时返回 Compiler 修复。只有 Blueprint 语义本身有问题才返回 Director。

### Phase 8：组装用户审批包

审批包包含：

#### 必需

- DaVinci Blueprint Cut 项目/时间线；
- 时间码 MP4；
- Blueprint 版本；
- 预览保真度说明；
- 已知限制；
- 用户需要判断的关键决定；
- 与父版本差异。

#### 按需

- Styleframe；
- 最强替代模板或段落的 A/B 预览；
- 一页式 sequence/Beat 导航；
- 时间线缩略图或 contact sheet。

一页式图只帮助定位，不替代视频。

### Phase 9：审批问题设计

不给用户展示素材理解、Paper、Radio 等内部过程，只围绕完整体验：

- 承诺和整体方向是否正确；
- 结构和重点是否正确；
- 节奏与情绪是否合适；
- 音乐/声音是否服务内容；
- 字幕、版式和动效是否在正确位置；
- 哪些具体时间段需要修改。

审批问题应中性，不预设用户会喜欢。

### Phase 10：获批后的 Production Manifest

只有目标 `blueprint-approval-package` 已被用户明确批准，且批准记录同时指向 Blueprint revision、时间线 revision 与 render fingerprint，才执行本阶段。

对每个 Beat：

- 保留已获批的结构、source range、切点、声音关系和视觉功能；
- 将真实预览中使用的资源直接固化为 Registry ID/version；
- 将 representative placeholder 映射到审批包已经说明的制作路线；
- 补齐制作级字体、插件、输入端口、素材绑定、参数范围、画幅、时长和渲染依赖；
- 标出仍不能确定性施工的 `production_blocker`；
- 写明哪些参数允许 Compiler 在获批范围内做帧级或技术性微调。

如果实际制作资源与用户看到的预览在运动、版式、强度、信息层级或品牌表达上存在实质差异，不能静默生成 Production Manifest。必须回到 Phase 3–8，做新的可播放预览并再次交给用户批准。

`production-manifest` 不重新导演，也不引入用户从未看过的视觉路线；它只是把获批路线提升为可确定性施工的合同。

## 8. 模板缺失和失败策略

### 8.1 缺功能

Registry 没有符合 effect intent 的能力：

- 不选功能错误但“差不多”的模板；
- 输出 `registry-capability-gap`；
- 如果效果不是理解必需，可使用清楚标注的 representative placeholder；
- 如果效果本身是审批关键，阻止该 Beat 标为 production preview；
- 返回用户/Registry 维护或 Director 重新决定是否需要该功能。

### 8.2 技术失败

模板存在但缺字体、插件、版本或资源：

- production 路线不可用；
- 保留候选；
- 可使用已声明 fallback；
- 没有 fallback 时返回 Compiler/环境；
- 不静默移除。

### 8.3 渲染太慢

可以：

- 降低预览分辨率；
- 缓存；
- 使用代表实现；
- 仅对关键 Beat production preview。

不能：

- 改变时间；
- 改变动效方向；
- 删除声音；
- 换成不同叙事功能。

## 9. 决策与拒绝账本

必须记录：

- 每个审批决定；
- 保真度；
- Registry 候选与备选；
- 风格、功能、注意力和技术理由；
- Styleframe 必要性；
- 占位代表/不代表什么；
- Compile 修复；
- 用户看到的限制；
- 父版本差异。

## 10. 停止与回退

返回 Director：

- Blueprint effect intent 不完整；
- 认知负担无法通过版式解决；
- 字幕与镜头信息冲突需要改 Beat；
- 缺少能表达核心意思的视觉方案；
- Preview 发现 Blueprint 内部语义冲突。

返回 Material Understanding：

- source range 与证据不一致；
- 片段连续播放与 Blueprint 描述相反；
- 关键动作或 UI 状态无法验证。

返回 Compiler：

- 时间线与 Manifest 不一致；
- 参数、插件、媒体、字幕或渲染技术失败。

必要时请求用户：

- 两个视觉路线会产生实质不同品牌或情绪，且 Brief/历史无法决定。

## 11. 交接合同

向 Compiler 提交：

- Blueprint ID；
- Preview Manifest ID；
- 编译模式；
- 精确 source/time ranges；
- 精确 Registry/placeholder 绑定；
- 参数和依赖；
- 轨道/层级意图；
- 渲染与烧录；
- 验证断言；
- 禁止更改项。

向用户提交：

- 可播放版本；
- 版本差异；
- 预览限制；
- 需要判断的问题。

## 12. 评测任务

- 结构正确但复杂效果未制作：代表实现是否不误导；
- 真实模板风格合适但功能错误：必须拒绝；
- 功能匹配但缺插件：不得标 production-ready；
- 9:16 字幕、人物嘴部和产品动作冲突：能识别认知/空间问题；
- 转场与镜头内推近同时存在：能分别表达；
- 音乐卡点与动效时序：可播放预览准确；
- 用户只改模板风格：不应重新导演；
- Blueprint 信息过载：应返回 Director，不擅自删内容；
- 父版本有已批准 Styleframe：默认保留；
- 一张时间线 PNG 看似清楚但运动错误：不能通过。

## 13. 禁止机械化

- 不要求每个 Beat production preview；
- 不按固定间隔放模板；
- 不按关键词相似度直接选模板；
- 不用“炫酷度”排序；
- 不把 Motion Graphics 和 Transition 混为一类；
- 不把 Transition 和 Camera Move 混为一类；
- 不用 Styleframe 代替动效预览；
- 不用时间线 PNG 代替 MP4；
- 不因实现成本高就改故事；
- 不让 Compiler 自主选择视觉路线。
