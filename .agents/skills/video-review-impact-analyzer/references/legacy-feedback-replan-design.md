> **历史设计警告：** 本文件只用于迁移追溯，不定义当前输入、输出或职责。不得复制其中旧 Artifact 名、Map、字段、枚举、状态或跨技能职责；当前接口只以父级 `SKILL.md` 与 `固定公共字段类型.md` 为准。

<!-- Legacy design retained for migration reference. The active Skill analyzes and routes feedback rather than replanning directly. -->

# Skill 设计：`video-feedback-replan`

## 目录

- [1. 能力定义](#1-能力定义)
- [2. 触发条件](#2-触发条件)
- [3. 输入 Artifact](#3-输入-artifact)
- [4. 输出 Artifact](#4-输出-artifact)
- [5. 明确非职责](#5-明确非职责)
- [6. 必读 References 规划](#6-必读-references-规划)
- [7. 专家思考程序](#7-专家思考程序)
- [8. 何时必须问用户](#8-何时必须问用户)
- [9. 分支、回退与合并](#9-分支回退与合并)
- [10. 停止与回退](#10-停止与回退)
- [11. 交接合同](#11-交接合同)
- [12. 评测任务](#12-评测任务)
- [13. 禁止机械化](#13-禁止机械化)

> 状态：设计稿。尚未创建正式 Skill。

## 1. 能力定义

该 Skill 管理用户对完整 Blueprint、Blueprint Cut、粗剪、精剪、成片或已交付版本的任意轮次反馈。

它不是“把用户说的话转成 timeline commands”，而是：

- 完整保留用户原话；
- 确认用户指向哪个版本和时间；
- 区分观看症状、根因假设和建议解法；
- 识别反馈指出的位置与真正应修改的位置可能不同；
- 锁定已接受部分；
- 选择最早必要回退节点；
- 生成新版本 Patch 和差异验收；
- 把任务路由给唯一 Owner。

循环次数没有上限。

## 2. 触发条件

收到任何修改、否定、追加、偏好变化或新目标：

- 蓝图反馈；
- MP4 时间码反馈；
- DaVinci marker；
- 粗剪/精剪/成片反馈；
- 交付后修订；
- 新素材或素材解释；
- 用户要求回到历史版本；
- 用户希望比较两个方向。

## 3. 输入 Artifact

- 用户原始反馈及附件；
- 目标版本的 render fingerprint；
- 目标 Blueprint、Preview Manifest、Compile Report；
- DaVinci marker/Beat mapping；
- 当前 version graph；
- 当前 lock set；
- 当前 Editorial Brief；
- 历史反馈与处理结果。

## 4. 输出 Artifact

- `review-observations`；
- `feedback-diagnosis`；
- 更新后的 `lock-set`；
- `impact-analysis`；
- `replan-patch`；
- `rollback-route`；
- 新版本完成后的 `version-diff` 和 `regression-checklist`。

不得直接编辑 Blueprint、Resolve 时间线或素材知识库。

## 5. 明确非职责

- 不自行选镜头；
- 不自行改结构；
- 不自行选模板；
- 不直接改参数；
- 不把用户建议当作唯一根因；
- 不要求用户按系统流程术语写反馈；
- 不限制修改次数；
- 不删除历史版本；
- 不强制 Picture Lock。

## 6. 必读 References 规划

- `references/feedback-capture-and-anchoring.md`
- `references/observation-diagnosis-prescription.md`
- `references/referred-pain.md`
- `references/feedback-taxonomy.md`
- `references/lock-set-and-impact.md`
- `references/rollback-router.md`
- `references/version-graph-and-diff.md`
- `references/ambiguity-policy.md`
- `references/regression-review.md`
- `references/evaluation-cases.md`

## 7. 专家思考程序

### Phase 0：保存原始反馈

创建不可变记录：

- 用户原文/原音；
- 附件；
- 提交时间；
- 目标版本；
- 用户给出的时间码、截图、marker 或语言锚点；
- 用户明确说喜欢/保持/不要的部分；
- 用户是否改变业务目标。

不在保存前摘要或“优化措辞”。

### Phase 1：确认版本与时间锚

#### 1.1 版本

反馈必须绑定：

- Blueprint revision；
- DaVinci timeline revision；
- render fingerprint。

用户引用旧版本时不能默认套到最新版本。

#### 1.2 锚点

按可靠度解析：

- 明确时间码；
- DaVinci marker；
- Beat/sequence 名称；
- 字幕/台词引用；
- 可辨认画面或动作；
- 全片描述。

同一句台词或相似画面出现多次时，不能自动选第一个。需要用上下文消歧。

### Phase 2：拆分原子反馈

一条长反馈可能包含多个独立要求。每个原子项保存：

- 原话片段；
- 时间范围；
- 观看症状；
- 用户情绪/重要性；
- 建议解法；
- 硬要求还是开放建议；
- 与其他项依赖。

不能把“前面太慢，后面产品细节又看不清，字幕也太抢”压成“节奏问题”。

### Phase 3：区分 Observation / Diagnosis / Prescription

#### 3.1 Observation

从用户语言提取可验证的观看体验：

- 不明白；
- 无聊；
- 太快来不及看；
- 没感觉；
- 期待落空；
- 不相信；
- 不知道看哪里；
- 动作/空间混乱；
- 听不清；
- 风格不对；
- 技术错误。

#### 3.2 Diagnosis hypotheses

为每个 Observation 提出多个可能根因：

- 素材理解错误；
- 承诺错误；
- 前置信息；
- 视点；
- Beat progression；
- Selects；
- 切点；
- 动作/空间；
- 音乐/声音；
- 字幕/图形；
- 模板/版式；
- 编译错误；
- 用户目标已经改变。

#### 3.3 Prescription

保存用户建议，例如：

- 换镜头；
- 加快；
- 加音乐；
- 删段；
- 换模板；
- 调字幕；
- 改颜色。

然后判断：

- 这是硬要求还是一种解法；
- 它是否解决 Observation；
- 是否会产生新问题；
- 是否与 lock/contract 冲突；
- 是否有更小或更准确的替代。

用户明确说“必须这样改”时，作为硬要求执行，除非技术或约束冲突；仍要记录它解决哪个问题。

### Phase 4：反馈分类

可多选：

- 理解 / 信息；
- 承诺 / 预期；
- 情绪；
- 节奏；
- 视觉注意力；
- 时空 / 动作连续；
- 声音可懂度；
- 风格 / 品牌；
- 技术；
- 新目标 / 新约束。

分类决定候选 Owner，但不直接决定最终回退层级。

### Phase 5：Referred Pain 向前诊断

对“某个时间段不好”的反馈，至少向前检查：

- 该段目标在哪里建立；
- 观众需要的信息是否更早缺失；
- 期待是否更早被错误建立；
- 情绪是否更早被音乐提前消耗；
- 答案是否已提前泄露；
- 该段是否在重复前一段；
- 上一个转折是否没有成立；
- 点击承诺是否从开场就不同。

向前检查到：

- 找到最早充分根因；
- 或确认问题确实局限在原范围。

不能无限追溯，也不能默认被指出的位置就是修改位置。

### Phase 6：交叉反馈与冲突

比较：

- 本轮不同原子项；
- 同一用户历史反馈；
- 不同评审者反馈；
- 已批准决定；
- 当前 Editorial Contract。

标记：

- 同向反馈；
- 表面冲突、实际可同时满足；
- 实质冲突；
- 后来反馈覆盖早期反馈；
- 用户新目标使旧批准失效。

评审人数多不等于某意见自动正确。记录受众身份和观看语境，寻找共同 Observation，不做简单投票。

### Phase 7：更新 Lock Set

#### 7.1 锁定

- 用户明确喜欢/批准；
- 用户要求保持；
- 未触及且与修改无依赖；
- 硬约束；
- 技术不变量。

#### 7.2 解锁

- 用户明确要求重做；
- 反馈证明该决定有问题；
- 上游目标改变导致依赖失效；
- 两个锁彼此冲突。

#### 7.3 影响传播

对每个拟议回退：

- 哪些锁完全不受影响；
- 哪些可以保持语义但实现变化；
- 哪些不可避免需要重新批准；
- 为什么。

### Phase 8：选择最小充分回退

#### 参数级 → Compiler

适用：

- 音量、位置、颜色、强度；
- Registry 资源不变的参数；
- Blueprint 明确允许的帧级微调；
- 技术错误。

#### 视觉路线级 → Preview

适用：

- 同一 effect intent 下的模板风格；
- Styleframe；
- 预览保真度；
- 占位方式；
- 不改变内容/Beat 的版式。

#### 镜头/切点、Beat、段落、结构 → Director

适用：

- source range；
- 选 take；
- 切点语义；
- 信息顺序；
- 节奏；
- 视点；
- 音乐/声音意图；
- 字幕信息策略；
- effect intent 是否存在；
- 承诺和结构。

#### 素材事实 → Material Understanding

适用：

- 理解错误；
- 用户纠正人物、事件、产品或 UI；
- 新素材；
- 关键连续证据缺失；
- 转写/同步改变。

#### Editorial Contract 重建

适用：

- 目标受众、平台、时长、核心卖点、品牌或期望行动改变；
- 仍由 Director Owner，但必须从 Contract 重新开始。

### Phase 9：生成 Replan Patch

Patch 必须包含：

- 用户 Observation；
- 不强制的 Diagnosis 假设；
- 硬约束；
- 建议解法的地位；
- 回退 Owner；
- 受影响范围；
- lock set；
- explicit unlock；
- 需要重新生成的 Artifact；
- 可复用的 Artifact；
- 新版本验收；
- 不得回归问题；
- 与父版本必须可比较的节点。

Patch 不直接写“把 clip X 的 out 改成 12.3 秒”，除非这是用户硬参数且 Owner 是 Compiler。

### Phase 10：路由和跟踪

创建版本节点：

- parent；
- patch；
- Owner；
- status；
- 预计受影响下游；
- 分支/替代方案。

Owner 完成后：

- Preview/Compiler 生成新可播放版本；
- Feedback Skill 获取新版本；
- 运行回归；
- 生成 diff；
- 交用户。

### Phase 11：回归审片

连续看新版本，检查：

- 本轮 Observation 是否解决；
- 用户 Prescription 如果是硬要求是否实现；
- lock 是否保持；
- 旧问题是否复发；
- 新的理解、节奏、情绪、注意力、动作、声音和技术问题；
- Blueprint/Resolve 是否一致；
- diff 是否准确。

Feedback Skill 不自行修复回归，而是创建新 observation/patch。

### Phase 12：用户版本说明

每轮说明：

- 基于哪个版本；
- 用户提出什么；
- 哪些根因假设被采用；
- 实际改了什么；
- 哪些部分被保留；
- 是否有不可避免的联动；
- 新版本在哪里；
- 仍有哪些已知限制。

不说“最终版”或“最后一次修改”，除非用户这样定义。

## 8. 何时必须问用户

只有在不问就会产生实质不同影片时暂停，例如：

- “更高级”同时可能指克制、奢华、科技或电影感，Brief 无法确定；
- 用户同时要求两个互斥方向；
- 用户指出事实错误，但新事实会改变全部结构且没有证据；
- 反馈目标版本不明且不同版本内容不同；
- 用户建议删除一段，但该段是 must-use 硬约束；
- 用户改变目标受众或核心卖点但没有指定新目标。

可以自主处理：

- 时间锚明确；
- Observation 和硬要求明确；
- 修改仅有一个合理 Owner；
- 可以保持 lock；
- 多种创意解法都在用户已批准方向内。

自主处理时把假设写入 Patch，供用户在下一版验证。

## 9. 分支、回退与合并

### 9.1 比较分支

用户想看两个方向时：

- 以同一父版本创建兄弟 Patch；
- 明确每个分支只改变什么；
- 保持其他变量；
- 分别 Preview/Compile；
- 用户选定后创建新父节点。

### 9.2 回到历史版本

- 不复制旧版文字说“已回退”；
- 验证旧 Blueprint、Timeline、Registry 和素材仍可用；
- 新建一个以历史版为内容来源、当前反馈为原因的版本节点；
- 保留当前版本历史。

### 9.3 合并

从 A 版本保留结构、B 版本保留视觉时：

- 先检查依赖；
- 由各 Owner 重新生成一致 Artifact；
- 不直接合并两个 DaVinci 时间线；
- 新版本记录两个 parent。

## 10. 停止与回退

停止并询问用户：

- 目标版本/锚点无法消歧；
- 关键反馈实质冲突；
- 新目标未定义；
- 用户要求会违反另一项未解除硬约束；
- 用户事实纠正缺乏足够信息且无法作为 uncertainty。

返回技术预检：

- 新增/替换素材；
- 用户报告文件无法播放；
- render 与本地时间码不一致。

返回对应 Owner，不能在本 Skill 内修。

## 11. 交接合同

向 Owner 提供：

- 目标父版本；
- 原始反馈引用；
- Observation；
- Diagnosis hypotheses；
- 硬要求；
- 回退层级；
- 影响范围；
- lock/unlock；
- 新验收；
- 不得回归。

向用户提供新版本时：

- 可播放链接/路径；
- 时间线版本；
- diff；
- 保留项；
- 已知限制；
- 下一轮可继续反馈。

## 12. 评测任务

- 用户说“这里无聊，给我加快”：根因在前段目标未建立；
- 用户说“换音乐”：实际是对白听不清；
- 用户说“字幕太抢”：同一时间还有 UI 和动作；
- 用户纠正素材事实：应回素材理解；
- 用户只改模板颜色：参数级，不重做结构；
- 用户先说 A、后明确说 not A：正确处理覆盖；
- 多位评审意见冲突：不多数投票；
- 用户反馈旧版本：不误改最新版；
- 用户要求回退到历史版本：历史不被覆盖；
- 用户提出第 27 轮修改：流程正常继续；
- 结构改变影响已批准 Beat：解释并重新批准；
- 同一反馈有三个问题：原子化处理。

## 13. 禁止机械化

- 不限制反馈次数；
- 不把每条反馈转成直接命令；
- 不默认用户建议是根因；
- 不只改被指出的时间点；
- 不每次整片重做；
- 不为少改而保留错误上游；
- 不删除旧反馈；
- 不把未提及部分自动解锁；
- 不宣布 Picture Lock；
- 不用“用户喜欢/不喜欢”替代可验证 Observation；
- 不用多数票替代受众和委托判断。
