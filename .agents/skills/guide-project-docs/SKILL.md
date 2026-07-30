---
name: guide-project-docs
description: 为创建、重写、拆分、审查或规划仓库级的目标、产品、架构、设计、端到端流程、执行计划、AGENTS、质量、可靠性、安全、生成文档与参考资料，按当前决策选择最少的项目文档指南；重组既有权威文档时保护已确认需求、目标设计、流程图与 roadmap 不因精简而丢失。仅在任务会改变项目理解、长期文档或文档体系时使用；局部代码修改、普通 Markdown 润色、翻译或仅按已批准方案实施时不要使用。
---

# 项目文档按需指南

## 职责

把 `docs/guides/agentic-software-development/` 当作按问题查阅的经验库，而不是需要整体服从的总提示词。

本技能只负责：

- 识别当前任务真正需要作出的文档或工程判断；
- 选择最少且最相关的指南；
- 帮助模型吸收经验、反例和适用边界；
- 区分“最少加载通用指南”与“完整理解受影响的项目事实”；
- 在重写、拆分和迁移既有文档时保护独有产品与架构知识；
- 防止指南目录、章节或问题清单变成输出模板。

本技能不替代仓库 `AGENTS.md`、当前产品规范、架构文档、合同、代码、测试和运行证据。发生冲突时，先遵守仓库指令和当前权威事实。

## 开始工作

1. 先读用户任务、适用范围内的 `AGENTS.md`，以及当前任务直接涉及的现有文档或代码。准备改写、拆分、迁移或删除的权威文档必须完整读取；一项语义同时由产品、架构和合同拥有时，也要读取这些本地真相来源。
2. 判断任务属于新建、局部更新，还是既有知识重组。新建时防止脑补；局部更新时保留无关语义；重组时默认进行保真迁移。
3. 用一句话说清当前缺少的判断，例如“这项能力的用户问题尚未成立”或“当前运行链路的状态所有者不清楚”。
4. 从下表选择一份主要指南并完整阅读。不要先读取整个指南目录。
5. 在 commentary 中简短说明读取了哪份指南、它要帮助解决哪个判断。
6. 只有主要指南无法覆盖一个已经出现的第二类具体判断时，才增加一份辅助指南。
7. 完成当前交付；若用户只要求审查、诊断或方案，不修改文件。

默认使用一份主要指南。复杂任务通常也只需要再补一份；如果感觉必须同时加载很多指南，先检查任务是否混合了多个可独立审阅的问题。不要因为指南正文带有交叉链接就递归读取。

最少加载的是通用指南，不是项目事实。不得因为选择了一份主要指南，就跳过受影响的产品规范、已接受决定、目标设计、合同、流程图、计划、代码或运行证据。

## 重组既有文档时保护语义

把文档优化理解为保真重构，不把“更短”“更贴近当前代码”或“更适合本轮切片”本身当作成功。

在大幅改写、改变文档职责或跨文件迁移前，先用临时笔记或当前任务说明盘点会改变项目理解的独有内容。不要求创建固定表格或永久审计文档，至少识别：

- 已确认的用户问题、产品承诺、非目标和成功含义；
- 已接受但尚未实现的目标设计与决定理由；
- 代表性用户流程、工程流程、状态和失败语义；
- 合同中的用户权利、不可逆边界和外部兼容承诺；
- roadmap、阶段退出证据和未批准决定。

让每项独有知识明确处于原地保留、迁移、合并、历史化或有证据废弃中的一种。当前代码未实现、当前切片未使用、文字较长或另一份文档理论上更合适，都不能单独证明应当删除。

始终区分当前实现、已接受目标、当前 active plan、长期 roadmap 和被替代历史。active plan 可以只激活完整产品的一部分，但不能自动覆盖产品范围、目标架构或 roadmap；目标设计不是当前事实，也不因此成为无效历史。

先完成迁移，再删除原文。确认目标文件真实存在、时间语境清楚、从入口可发现、包含在准备交付的版本化变更中，并覆盖原有产品语义、设计理由和重要图。未跟踪的新文件或只有未来迁移说明的空链接不算完成。

若改写会删除或显著弱化已接受产品要求、目标架构、代表性流程图、合同边界或长期路线，先呈现语义差异与无去向内容；没有用户决定或替代证据时，不进行破坏性重写。

## 选择主要指南

指南根目录为 [`docs/guides/agentic-software-development/`](../../../docs/guides/agentic-software-development/)。

| 当前真正要解决的问题 | 读取 |
| --- | --- |
| 文档体系、知识放置、唯一真相、是否需要新文件 | [`01_REPOSITORY_AS_RECORD_SYSTEM.md`](../../../docs/guides/agentic-software-development/01_REPOSITORY_AS_RECORD_SYSTEM.md) |
| 根或局部 `AGENTS.md` 的内容、长度、导航和约束 | [`02_AGENTS_MD.md`](../../../docs/guides/agentic-software-development/02_AGENTS_MD.md) |
| `ARCHITECTURE.md`、design doc、`DESIGN.md`、`FRONTEND.md` 或架构边界 | [`03_ARCHITECTURE_DESIGN_AND_FRONTEND.md`](../../../docs/guides/agentic-software-development/03_ARCHITECTURE_DESIGN_AND_FRONTEND.md) |
| product spec、真实用户问题、范围、字段语义或 `PRODUCT_SENSE.md` | [`04_PRODUCT_SPECS_AND_PRODUCT_SENSE.md`](../../../docs/guides/agentic-software-development/04_PRODUCT_SPECS_AND_PRODUCT_SENSE.md) |
| `PLANS.md`、执行计划、代码库研究、跨会话工作或技术债 | [`05_PLANS_RESEARCH_AND_TECH_DEBT.md`](../../../docs/guides/agentic-software-development/05_PLANS_RESEARCH_AND_TECH_DEBT.md) |
| 质量诊断、关键用户旅程、故障模型、信任边界或安全判断 | [`06_QUALITY_RELIABILITY_AND_SECURITY.md`](../../../docs/guides/agentic-software-development/06_QUALITY_RELIABILITY_AND_SECURITY.md) |
| generated docs、数据库结构视图或长期外部 reference | [`07_GENERATED_AND_REFERENCES.md`](../../../docs/guides/agentic-software-development/07_GENERATED_AND_REFERENCES.md) |
| 文档演进、既有知识重组、重复真相、Codex 协作、职责重叠或多代理边界 | [`08_EVOLUTION_AND_CODEX_COLLABORATION.md`](../../../docs/guides/agentic-software-development/08_EVOLUTION_AND_CODEX_COLLABORATION.md) |
| 明确需要研究成熟产品、专家经验、构建或购买、采用或创新 | [`09_EXTERNAL_RESEARCH_AND_LOCAL_INNOVATION.md`](../../../docs/guides/agentic-software-development/09_EXTERNAL_RESEARCH_AND_LOCAL_INNOVATION.md) |
| `GOALS.md`、跨任务方向、优先级、非目标或成功证据 | [`10_GOALS_MD.md`](../../../docs/guides/agentic-software-development/10_GOALS_MD.md) |
| 流程图、跨边界长链路、异步状态、外部副作用、恢复或工程证据 | [`11_END_TO_END_FLOWS_AND_ENGINEERING.md`](../../../docs/guides/agentic-software-development/11_END_TO_END_FLOWS_AND_ENGINEERING.md) |

只有在解释整套指南的定位或审查指南体系本身时，才读取 [`README.md`](../../../docs/guides/agentic-software-development/README.md)。普通文档任务不需要先读它。

Skill 编写不属于本技能的责任。处理 Skill 时使用专门的 Skill 创建或维护能力，不要把 `SKILL_AUTHORING_EXPERIENCE.md` 连同项目文档指南一起加载。

## 何时增加辅助指南

根据任务中已经出现的事实增加，不根据“以后也许涉及”增加：

- 产品问题已经成立，但确实需要站外研究成熟机制：`04` 加 `09`。
- 架构地图涉及长时、异步或不可确认副作用：`03` 加 `11`。
- 端到端链路暴露具体可靠性或安全风险：`11` 加 `06`。
- 执行计划仍包含未解决的架构选择：先回到 `03`，不要让 `05` 代替设计。
- 目标冲突需要落实到一项具体用户能力：`10` 加 `04`。
- 文档审查涉及大幅重写、拆分迁移、重复、时间错位或多代理共同拥有决定：领域指南加 `08`。

反过来，简单 product spec 不因“产品都应研究”自动加载 `09`；普通架构地图不因存在流程就自动加载 `11`；局部计划也不自动加载目标、产品、架构和质量全部文档。

## 使用指南而不套模板

- 把指南中的规则、默认做法、启发式和例子按其原有强度理解，不要统一升级为“必须”。
- 提取会改变当前判断的内容，不复制指南章节或审阅问题作为文档栏目。
- 不因为指南介绍某种文件、图、字段、状态或流程就创建它；先证明当前读者和决定需要它。
- 示例只帮助理解选择依据，不规定本项目的组件名、服务数量、Schema 或输出形状。
- 保留已确认事实、当前选择、候选方案和未知之间的差异。
- 不把“尚未实现”改写成“尚未决定”，也不把“本轮不实施”改写成“完整产品不需要”。
- 对开放、审美、探索或新颖任务保留多个合理方向；工程防错经验不能替代领域创造性判断。
- 需要硬约束时，指出它来自安全、不可逆后果、外部合同、仓库规则还是可重复验证的不变量。

## 停止加载并交付

当已经能够用现有事实和所选指南解释以下内容时，停止继续读取：

- 当前文档要帮助谁作出什么判断；
- 哪些内容是真实约束，哪些只是可调整的经验；
- 哪个未知仍需研究、原型、实现或人工决定；
- 本次应当创建、修改、保留或不创建什么。

交付前快速检查：

- 是否读取了与任务无关的指南，或把问题清单变成了模板；
- 是否为未来可能性新增字段或文档；
- 是否把当前实现、已接受目标、active plan、roadmap 和历史混成同一时间层次；
- 被删除的独有知识是否已有明确去向或废弃证据；
- 新建的迁移目标是否真实存在、可发现并出现在 `git status` 或交付差异中；
- 流程图、架构图和状态图原来支持的判断是否仍有载体；
- 是否给当前任务留下了结合证据继续推理的空间。
