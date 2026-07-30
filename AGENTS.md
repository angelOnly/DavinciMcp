# DavinciMcp 仓库地图

## 仓库身份

DavinciMcp 当前是一个本地 FastMCP 到 DaVinci Resolve Studio 脚本 API 的适配器。长期方向是把它演进为本地、版本化、可审核的视频剪辑产品，但目标文档中的网页、状态、编排、编译、验证和反馈组件目前尚未实现。

判断当前事实时以代码、测试和真实只读/隔离运行证据为准；判断产品方向时以 `GOALS.md`、产品规格和已接受 ADR 为准。目标设计、合同草案和计划不等于实现。

## 从哪里开始读

按当前任务选择最少必要文档：

- 当前系统和代码位置：[当前架构](docs/architecture/ARCHITECTURE.md)
- 跨任务方向与取舍：[当前目标](GOALS.md)
- 完整产品行为：[产品规格](docs/product/PRODUCT_SPEC.md)
- 完整产品流程、责任和状态：[工作流](docs/product/WORKFLOWS_AND_STATES.md)
- 完整目标组件与边界：[目标产品架构](docs/design/TARGET_PRODUCT_ARCHITECTURE.md)
- 当前验证子集：[demo 纵向切片设计](docs/design/DEMO_VERTICAL_SLICE.md)
- 完整目标合同：[管线合同](docs/contracts/PIPELINE_CONTRACTS.md) 与 [反馈版本合同](docs/contracts/FEEDBACK_VERSION_CONTRACT.md)
- 验证证据：[QA 证据合同](docs/quality/QA_EVIDENCE_CONTRACT.md)
- 实施顺序：[纵向切片计划](docs/plans/IMPLEMENTATION_PLAN.md)
- 已接受且不能无痕改写的决定：[ADR 索引](docs/architecture/adr/README.md)
- 首条代表性产品故事及其证据边界：[产品规格](docs/product/PRODUCT_SPEC.md#23-首条待验证产品故事) 与 [demo 纵向切片设计](docs/design/DEMO_VERTICAL_SLICE.md)
- 仓库级文档任务的按需指南：[项目文档路由 Skill](.agents/skills/guide-project-docs/SKILL.md)

`docs/guides/` 是思考方法，不是项目需求或必须复制的目录模板。处理会改变项目理解、长期文档或文档体系的任务时，使用文档路由 Skill 按问题直接选择最少相关指南；普通文档任务不先加载指南 README，也不一次读取全部指南。

## 当前代码地图

- `server.py`：FastMCP 服务入口，注册资源和工具。
- `resolve_api.py`：DaVinci Resolve 脚本 API 适配。
- `resolve_env.py`：Resolve 脚本模块和 Python 运行环境探测。
- `run_server.ps1`：Windows 上的兼容启动入口。
- `tests/`：当前只有 API 方法存在性、Fusion composition 和环境路径测试。
- `.agents/skills/`：仓库级技能源码。目录存在不代表可以用于生产。
- `schemas/`：当前为空。只在纵向切片中出现真实生产者、消费者和测试后逐个加入 Schema。
- `artifacts/`：未来运行产物位置；当前不能被当作已实现产物存储。

## 关键事实、目标与状态不要混写

- `ARCHITECTURE.md` 的“当前已实现系统”只写代码、测试和运行证据能够证明的现实。
- 产品、流程、目标设计和合同上的“草案”表示仍需用户、实现或运行证据校正；它们是当前完整方案，不是已实现事实，也不是可因 demo 未使用而删除的历史。
- ADR 的“已接受”表示该目标决定继续约束后续设计；它不证明代码已经实现。反转时新增替代 ADR，并更新索引中的替代关系。
- 实施计划的“待实施”只说明怎样验证当前切片，不覆盖完整产品范围。
- 合同只保护跨边界语义，不通过字段数量证明完整；真实 Schema 落地后，结构事实以 Schema 和生成文档为准。
- 实现并验证后，才把稳定结果写回当前架构和生成文档。

若文档冲突：

1. 当前行为：代码、测试、真实运行证据优先；
2. 产品方向和用户行为：`GOALS.md` 与产品规格；已接受架构选择：ADR；
3. `GOALS.md`、产品规格与已接受 ADR 彼此冲突时，视为权威文档不一致，停止依赖该冲突继续设计或实施并显式解决；改变已接受架构决定时新增替代 ADR，任何一方都不得静默覆盖另一方；
4. 结构事实：实现后的 Schema/生成文档优先于手写字段表；
5. 示例、历史计划、未版本化本地证据和技能草稿不能覆盖上述权威来源。

## 当前代表性验证

[demo 纵向切片设计](docs/design/DEMO_VERTICAL_SLICE.md) 保存当前代表性验证场景，不是产品定义。它用于检验完整产品中的输入恢复、真实预览、版本化反馈、独立验证和结果未知语义。完整需求仍以产品规格、目标工作流和目标架构为准；切片完成后使用第二个真实项目检验抽象。

本机若存在未纳入 Git 的 `work/` 运行产物，只能作为补充证据，不能成为干净检出无法发现的权威入口。需要长期约束产品或实现的结论应压缩回写到相应版本化文档、测试或生成事实中。

## 后果严重的本地约束

- 未经用户明确授权，不执行 DaVinci 写操作。
- 任何获准写入都先确认确切数据库、隔离项目、新时间线和禁止覆盖对象。
- 当前 `demo` 项目及既有时间线默认只读。
- 超时或断连后的潜在写入是 `outcome_unknown`；证明未产生副作用前不得重发。
- MCP 返回成功不证明真实时间线符合计划。
- 专业规划决定剪什么；编译器决定怎样表达；执行器只执行；独立验证核对事实；用户决定是否接受。
- 不支持的素材、效果、模板或字体不能静默替换。
- 输入快照、蓝图、时间线、渲染、反馈和审核决定采用新版本，不覆盖历史。
- 用户提交媒体默认已获其合法使用授权；当前产品不做版权、许可或来源核验。

## 技能

仓库技能位于 `.agents/skills/<skill-name>/SKILL.md`。

- 技能 YAML 只保留 `name` 和 `description`。
- 媒体上传、FFmpeg、FunASR、项目状态、编译器和共享存储属于应用代码，不放进技能。
- 技能负责有边界的专业判断，不直接管理项目状态或执行 Resolve 写入。
- 未绑定精确 Git 修订、合同版本、模型和评测证据的技能不得描述为生产可用。
- 未经用户明确授权，不修改另一个代理正在处理的技能。

## 实现与验证

软件要求 Python `>=3.10,<3.12`。Windows 连接 Resolve 时使用 `run_server.ps1` 和兼容的普通 CPython/已配置 Conda 环境，不直接用不兼容的独立运行时启动 `server.py`。

常用检查：

```powershell
python -m unittest discover -s tests -v
python -m py_compile server.py resolve_api.py resolve_env.py
git diff --check
git status --short
```

若项目虚拟环境存在，优先使用其中的 Python。真实 Resolve 测试必须说明：

- 是只读还是写入；
- 目标数据库、项目和时间线；
- 哪些结果是真实、模拟或人工证据；
- 如何证明没有修改禁止对象。

不同改动的完成证据不同：

- 代码：针对性测试，必要时完整单元测试和隔离集成证据；
- 合同/Schema：正例、反例、生产者、消费者和迁移说明；
- 文档：链接、术语、当前/目标时态、`git diff --check` 和差异审阅；
- 用户流程：真实可观察结果，不能只检查文件已创建。

## 文档维护

- 核心文档直接原地迭代，用 Git 历史保存版本；不创建 `_v2`、`_final`。
- 已接受 ADR 需要反转时新增替代 ADR，不把原决定改成相反含义。
- 过早设计可以标为推迟；推迟不等于删除已接受方向。
- 新字段必须说明生产者、消费者、决定/验证用途和缺失后果。
- 本轮不一次性实现全部目标 Schema；完整产品语义继续保存在产品规格、目标设计和合同中，只随真实切片证据校正。
- 不修改 `docs/guides/` 来迎合本项目方案；指南与项目决定保持分离。
- 保留用户无关改动和未跟踪资产，除非用户明确要求处理。

复杂任务应先复原当前链路，再更新 design doc 或实施计划。简单、局部且已有清晰模式的任务不需要额外创建研究或计划文档。
