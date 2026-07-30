# DavinciMcp 当前架构

> 状态：当前已实现系统
>
> 核对日期：2026-07-30
> 本文只描述代码、测试和只读运行证据能够证明的现实。完整目标系统见 [目标产品架构](../design/TARGET_PRODUCT_ARCHITECTURE.md)，当前实施验证见 [首条纵向切片设计](../design/DEMO_VERTICAL_SLICE.md)。

## 1. 系统边界

DavinciMcp 当前是一个本地 FastMCP 服务，把 MCP 工具和资源直接适配到 DaVinci Resolve Studio 的 Python 脚本 API。

它不是当前目标文档所描述的完整视频剪辑产品。仓库中尚未实现网页项目控制台、持久项目状态、媒体证据服务、专业规划编排、蓝图编译、不可变产物存储、反馈影响计算或独立时间线验证。

## 2. 已确认的真实调用链

```mermaid
flowchart LR
    C["MCP 客户端"] -->|"工具调用或资源读取"| S["FastMCP<br/>server.py"]
    S -->|"Python 方法调用"| A["ResolveAPI<br/>resolve_api.py"]
    A -->|"定位环境、加载模块"| E["resolve_env.py<br/>DaVinciResolveScript"]
    E -->|"Resolve Scripting API"| R["DaVinci Resolve Studio"]
    R -->|"对象或返回值"| A
    A -->|"字符串化结果"| S
    S -->|"MCP 响应"| C
```

这条链路没有领域编排层。调用方直接选择工具、参数和调用顺序；服务端没有蓝图、执行计划、版本图或独立验证来限制写操作。

## 3. 当前代码职责

| 文件 | 当前职责 | 不承担的职责 |
| --- | --- | --- |
| `server.py` | 创建 FastMCP 服务；注册 6 个资源和 32 个工具；把参数转给 `ResolveAPI`；把结果转成文本 | 项目状态、剪辑判断、版本保护、执行计划、独立验证 |
| `resolve_api.py` | 连接 Resolve；访问项目管理器、项目、媒体池、时间线、Gallery 和 Fusion 等对象；封装具体脚本 API 调用 | 用户流程、合同验证、幂等、结果未知对账 |
| `resolve_env.py` | 查找脚本模块；选择安全 Python 运行环境；预检 `fusionscript` 导入风险 | Resolve 业务能力发现、写前环境快照 |
| `run_server.ps1` | 为本地进程选择兼容 Python 3.10 环境并配置 Resolve 脚本变量 | 长时任务托管、队列、状态恢复 |
| `tests/test_api_contract.py` | 检查 `server.py` 调用的方法存在于 `ResolveAPI`；检查 Fusion 节点使用传入 composition | 真实 Resolve 行为、MCP 协议结果、时间线正确性 |
| `tests/test_resolve_env.py` | 检查脚本模块路径探测与 `sys.path` 注入 | 实际 DLL 兼容、Resolve 连接稳定性 |

## 4. 当前 MCP 表面

### 4.1 只读资源

当前注册 6 个资源：

- `system://status`
- `project://current`
- `timeline://current`
- `mediapool://current`
- `gallery://albums`
- `timeline://items`

资源读取通过当前 Resolve 上下文即时查询，没有不可变快照或内容指纹。

### 4.2 工具

当前注册 32 个工具，按用途可分为：

- 连接与项目：`refresh`、`create_project`、`load_project`、`save_project`、`export_project`、`import_project`、`open_page`
- 媒体池与时间线：`create_timeline`、`set_current_timeline`、`import_media`、`add_sub_folder`、`append_to_timeline`、`create_timeline_from_clips`、`import_timeline_from_file`
- Fusion、调色与属性：`execute_lua`、`create_fusion_node`、`set_clip_property`、`add_color_node`、`set_current_version`
- 项目、轨道与音频：`set_project_setting`、`add_track`、`set_track_name`、`enable_track`、`set_audio_volume`、`set_track_volume`
- 渲染、标记与静帧：`start_project_render`、`add_timeline_marker`、`save_still`、`apply_still`
- 播放控制：`play_timeline`、`stop_timeline`、`set_playhead_position`

“工具存在”只证明调用入口存在。当前自动化测试没有证明每个工具在真实 Resolve 版本、项目状态和素材条件下都能成功，也没有证明调用后结果符合用户意图。

## 5. 当前状态和数据所有权

当前进程不保存产品级项目状态。

- 当前项目、当前时间线、媒体池和 Gallery 状态由 Resolve 持有；
- MCP 服务在调用时读取或修改 Resolve 对象；
- 剪辑要求、输入快照、蓝图、反馈、版本关系和审核决定没有权威存储；
- 写操作没有仓库级稳定操作标识、幂等键或禁止覆盖断言；
- 工具返回值没有被转成可独立验证的执行日志和时间线快照。

因此，当前 Resolve 项目既是外部执行环境，也是调用方事实上的工作上下文。目标设计会把项目状态和创意决定移到明确的产品责任中，但该变化尚未实现。

## 6. 只读运行证据

第一阶段审计在本机观察到：

- Python 3.10.11 可以加载当前服务并连接 Resolve；
- 可以读取名为 `demo` 的当前项目及其既有时间线；
- MCP 工具和资源能够被枚举；
- `work/demo_60s_highlight_20260728` 存在真实素材分析、蓝图和人工制作证据。

这些是一次性只读观察，不是持续回归测试。它们不能证明安全写入、渲染、版本保护或反馈闭环。

## 7. 已知缺口和风险

### 7.1 已观察的适配缺陷

- 部分媒体池读取把 `GetClips()` 或 `GetSubFolders()` 返回的字典当作普通可迭代对象使用，可能遍历到键而不是对象；
- Gallery 读取失败会被包装为空结果，调用方无法区分“确实没有相册”和“读取失败”。

在修复并测试前，相应资源不能作为独立验证证据。

### 7.2 写操作风险

当前写工具通常直接作用于当前 Resolve 上下文：

- 没有统一的新时间线命名和父版本保护；
- 没有写前环境指纹；
- 超时后不能可靠区分失败与结果未知；
- 没有只读对账流程；
- `execute_lua` 允许调用方绕过结构化操作边界；
- 工具返回成功后没有时间线符合性检查。

因此当前工具适合受控直接操作和能力探测，不足以直接承担自动化产品承诺。

### 7.3 测试边界

现有 4 个单元测试主要验证 Python 方法和环境辅助逻辑。当前没有：

- 真实 Resolve 集成测试；
- MCP 资源内容测试；
- 写操作隔离或不覆盖测试；
- 渲染可播放性测试；
- 计划与时间线对照测试；
- 超时、重复调用和结果未知测试；
- 输入快照、版本、反馈或用户审核测试。

## 8. 当前尚不存在的目标组件

以下名称只属于产品规格、设计或已接受 ADR，不属于当前架构：

- 本地网页项目控制台；
- 项目接口与状态所有者；
- 不可变输入快照和版本图；
- 媒体预检与证据访问；
- 专业剪辑规划责任；
- 编排器；
- 确定性蓝图编译器；
- Resolve 写入计划与对账；
- 不可变产物存储；
- 独立时间线与渲染验证；
- 审核包、反馈影响和返回路由；
- 制作能力目录。

完整目标责任与架构保存在 [TARGET_PRODUCT_ARCHITECTURE.md](../design/TARGET_PRODUCT_ARCHITECTURE.md)；首条验证对象和实验顺序记录在 [DEMO_VERTICAL_SLICE.md](../design/DEMO_VERTICAL_SLICE.md)。实现并通过真实证据后，稳定部分才迁回本文。

## 9. 已接受 ADR 如何理解

`docs/architecture/adr/` 中的 ADR 均记录已接受的产品或架构方向，但“已接受”不等于“已实现”。

当前适用方式：

- ADR-0005 已由 `.agents/skills` 目录布局体现，但生产技能验证仍未实现；
- ADR-0001 至 ADR-0004、ADR-0006 至 ADR-0012 主要约束目标设计；
- 首条纵向切片只激活完成真实场景所需的最小部分；
- 推迟某项 ADR 的完整机制不等于推翻决定；
- 若真实 Resolve 证据要求反转已接受决定，应新增替代 ADR，而不是悄悄改写历史。

## 10. 当前架构的更新规则

只有满足以下条件的能力才写进本文：

1. 代码已经存在；
2. 对应测试或只读/隔离运行证据存在；
3. 失败边界和当前限制能够说明；
4. 文档没有把计划中的下一步写成现在时。

目标设计改变时更新 design doc；实施顺序改变时更新计划；实现并验证后再更新当前架构。
