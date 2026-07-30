> **历史设计警告：** 本文件只用于迁移追溯，不定义当前输入、输出或职责。不得复制其中旧 Artifact 名、Map、字段、枚举、状态或跨技能职责；当前接口只以父级 `SKILL.md` 与 `固定公共字段类型.md` 为准。

<!-- Legacy design retained for migration reference. Deterministic compilation belongs to application code. -->

# Skill 设计：`davinci-blueprint-compiler`

## 目录

- [1. 能力定义](#1-能力定义)
- [2. 触发条件](#2-触发条件)
- [3. 输入 Artifact](#3-输入-artifact)
- [4. 输出 Artifact](#4-输出-artifact)
- [5. 明确非职责](#5-明确非职责)
- [6. 必读 References 规划](#6-必读-references-规划)
- [7. 编译模式](#7-编译模式)
- [8. 专家施工程序](#8-专家施工程序)
- [9. Compile Gap 分类](#9-compile-gap-分类)
- [10. 幂等与重试](#10-幂等与重试)
- [11. 停止条件](#11-停止条件)
- [12. 交接合同](#12-交接合同)
- [13. 评测任务](#13-评测任务)
- [14. 禁止机械化](#14-禁止机械化)

> 状态：设计稿。尚未创建正式 Skill。

## 1. 能力定义

该 Skill 是确定性施工与审计层。它将完整 Blueprint 和 Preview/Production Manifest 转换成 Resolve Plan，再通过 DaVinci MCP、Resolve API 或受控的 FCPXML 路径创建真实项目、媒体池、版本化时间线、模板、字幕、声音和渲染。

“编译”意味着：

- 输入语义已经由上游决定；
- 同一输入应产生可重复、可审计的时间线；
- 无法实现时返回具体 gap；
- 不允许施工层顺便重新导演。

## 2. 触发条件

- Blueprint 已验证；
- Preview/Production Manifest 已验证；
- 对应素材、Registry 和技术环境版本明确；
- 所有 source range、轨道角色、模板和参数足以执行；
- 用户/项目允许创建新的 DaVinci 时间线；
- 当前 DaVinci MCP/Resolve 连接可用。

## 3. 输入 Artifact

- `editorial-blueprint`；
- `blueprint-preview-manifest` 或 `production-manifest`；
- `technical-preflight-report`；
- Registry 精确版本；
- DaVinci 项目环境报告；
- 父 compile report；
- compile mode：preview / production / delivery。

## 4. 输出 Artifact

- `compile-plan`；
- 新 DaVinci 项目/时间线；
- 可选 FCPXML；
- `compile-report`；
- `resolve-audit`；
- `compile-gap`；
- 预览 MP4、制作 render 或母版候选。

## 5. 明确非职责

- 不改 Blueprint 的结构、Beat、镜头和声音意图；
- 不从素材库自行找替代镜头；
- 不从 Registry 自行找“差不多”的模板；
- 不改字幕文案；
- 不因轨道实现方便而改变主导关系；
- 不静默删除失败效果；
- 不覆盖旧时间线；
- 不把 MCP 返回 success 当作成片正确。

## 6. 必读 References 规划

- `references/resolve-plan-contract.md`
- `references/media-pool-and-source-binding.md`
- `references/timeline-track-and-timecode.md`
- `references/fcpxml-boundary.md`
- `references/registry-fusion-and-template-binding.md`
- `references/audio-subtitle-and-marker-binding.md`
- `references/compile-audit.md`
- `references/failure-return-routing.md`
- `references/evaluation-cases.md`

正式 Skill 创建时还应读取当前 DaVinci MCP 自身的工具说明和项目技术约束。

## 7. 编译模式

### 7.1 Preview

- 创建 Blueprint Cut；
- 允许 Manifest 声明的代表实现和占位；
- 保持真实镜头、切点和核心声音；
- 使用预览分辨率/缓存；
- 烧录版本、时间码和 preview 标识；
- 不执行最终调色和混音。

### 7.2 Production

- 使用 Blueprint 批准结构；
- 绑定真实模板、字体、插件和媒体；
- 按批准范围做精确帧级微调；
- 建立可继续人工精修的轨道与命名；
- 保留 Blueprint Beat/decision marker；
- 输出粗剪/精剪候选。

### 7.3 Delivery

- 只对最新目标版本；
- 回链原片；
- 检查代理；
- 应用最终字幕、混音、调色和输出规格；
- 不负责创意内容 QC，但消费其通过状态；
- 输出母版候选给 delivery QC。

## 8. 专家施工程序

### Phase 0：环境与版本预检

读取：

- Resolve 版本与 Studio/Free；
- 当前数据库、项目和媒体存储；
- 时间线帧率与项目帧率限制；
- 色彩管理；
- 已安装字体、插件和模板；
- Registry 路径与版本；
- MCP/API 能力；
- 磁盘空间和输出位置；
- 父时间线。

验证：

- Manifest 所需能力是否存在；
- 所有路径是否可访问；
- 素材 ID 是否与 preflight 指纹一致；
- source timecode 是否可解析；
- 代理/原片映射；
- 不会覆盖既有项目/时间线；
- 所有输出将创建新版本。

失败时先输出 gap，不执行半套创意时间线。

### Phase 1：生成 Resolve Plan

把 Blueprint/Manifest 展开为确定性计划：

- 项目设置；
- 新时间线名称；
- 轨道角色与顺序；
- media pool bin；
- source ID → Resolve media item；
- 每个 Beat → timeline items；
- timeline in/out；
- source in/out；
- handles；
- retime/reframe；
- transition；
- camera move；
- 音频、音乐、SFX、环境和静默；
- 字幕和图形；
- Registry ID/version/inputs/parameters；
- marker 和注释；
- render；
- 验证断言。

如果某字段仍是“选择合适的模板”“大概加快”“看情况裁切”，Plan 不可编译，返回 Owner。

### Phase 2：选择执行路径

#### 2.1 DaVinci MCP / Resolve API

优先用于：

- 直接创建项目、媒体池和时间线；
- 可精确控制的片段和轨道；
- Resolve 专有字幕、Fusion、Fairlight 和模板；
- 后续需要继续修改和审计。

#### 2.2 FCPXML

可以用于：

- 基础时间线批量建立；
- 片段、轨道、时间码和基础转场的交换；
- 当前 MCP 对基础时间线操作不足，但 Resolve 导入可靠。

不能依赖它完整表达：

- 复杂 Fusion；
- 第三方模板；
- Fairlight 路由和自动化；
- 所有变速/光流；
- Resolve 专有效果与参数；
- 字体和插件依赖。

如果使用 FCPXML：

1. 先导入基础结构；
2. 获取真实 Resolve item 映射；
3. 再通过 MCP/API 应用专有效果；
4. 最终以 Resolve audit 为准，不以 XML 文本为准。

#### 2.3 混合路径

可以，但 Plan 必须说明哪部分由哪种路径负责，避免重复创建或时间码漂移。

### Phase 3：创建版本化项目与时间线

- 使用不可冲突命名；
- 记录父版本；
- 创建新时间线；
- 设置帧率、分辨率、起始时间码和色彩；
- 建立规范 bins；
- 写入 Blueprint/compile metadata；
- 不修改父时间线。

如果 Resolve 限制某些设置只能在项目创建时确定，必须在创建前验证，不能导入后才发现错帧率。

### Phase 4：素材导入与绑定

每项素材：

- 按 stable media ID 和 fingerprint 解析；
- 验证实际路径；
- 验证时长、帧率和时间码；
- 导入正确原片或代理；
- 记录 Resolve media item ID；
- 验证离线状态；
- 绑定音频声道；
- 保持原片回链。

禁止用文件名相同就认为是同一素材。

### Phase 5：建立基础时间线

按 Blueprint 顺序：

- 放置 source ranges；
- 应用 source/timeline in/out；
- 保持帧边界；
- 创建 video/audio track；
- 处理 J/L cut；
- 应用明确变速；
- 添加 transition 和 camera move；
- 建 marker：sequence、Beat、effect intent、review；
- 记录每个 Beat 对应 item。

允许微调只在 Blueprint 明确的 frame tolerance 内。超出即为差异，不能自行“为了顺滑”修改。

### Phase 6：声音与音乐绑定

- 绑定对白/同期声；
- 处理明确的声道；
- 放置环境、SFX 和音乐；
- 实现 J/L cut、声桥和静默；
- 应用 Manifest 的 guide gain、fade 和 pan；
- 保留 delivery 前的可调整性；
- 不让自动音频工具重新决定音乐时长或对白结构。

Preview 模式可使用 guide mix；Production/Delivery 按各自合同升级。

### Phase 7：字幕、图形和模板

#### 7.1 字幕

- 使用批准文本和时间；
- 应用断行、位置、安全区和样式；
- 保持说话人和重要声音标识；
- 验证横竖版；
- 不能自动改写文案。

#### 7.2 模板

对每个 Registry binding：

- 验证 ID/version；
- 验证文件/插件/字体；
- 验证 input port；
- 绑定文本、图片、视频、颜色等输入；
- 应用明确参数；
- 验证 duration/stretch；
- 放在指定轨道/Fusion 层级；
- 验证实际渲染；
- 保存资源与 item 映射。

#### 7.3 Transition / Camera Move

分别实现和审计。即使同一模板同时提供二者，也要验证：

- 镜头连接语义；
- 单镜头内部运动；
- source handles；
- 方向和持续；
- 与关键动作、字幕和构图的冲突。

### Phase 8：自动一致性审计

至少检查：

- Blueprint 所有 sequence/Beat 都有 Resolve 映射；
- source media ID 和指纹；
- source in/out；
- timeline in/out 和持续时长；
- 轨道角色；
- 切点和允许差异；
- 变速；
- 音频、音乐、SFX、静默；
- 字幕文本/时间/样式；
- Registry ID/version/parameters；
- transition/camera move；
- marker；
- 离线素材；
- 缺字体/插件；
- 代理状态；
- timeline 总时长；
- render 配置。

任何差异必须：

- 在 tolerance 内明确通过；
- 或标 FAIL；
- 不得省略。

### Phase 9：渲染与播放审计

工具层成功后仍需：

- 渲染指定范围；
- 验证文件存在、时长、帧率、音频和可解码；
- 检查首尾、黑帧、离线帧和水印/版本；
- Preview 模式验证烧录时间码；
- 对模板关键帧抽查实际输出；
- 标出仍需人工连续播放检查的项。

Compiler 不评价故事是否好，只评价：

- 是否忠于 Plan；
- 是否技术成功；
- 是否可播放；
- 是否存在实现差异。

### Phase 10：报告与版本登记

输出：

- compile plan fingerprint；
- DaVinci project/timeline ID；
- Beat/item mapping；
- 每项断言 PASS/FAIL；
- 所有差异；
- compile gap；
- render fingerprint；
- 父版本；
- 新时间线；
- 可回退信息。

## 9. Compile Gap 分类

| Gap | 返回 |
|---|---|
| source range 不存在/证据不一致 | Material Understanding / Director |
| Blueprint 指令含糊或冲突 | Director |
| Registry 没有功能候选 | Preview |
| 模板文件/字体/插件缺失 | Preview / 环境维护 |
| 模板参数未暴露或超范围 | Preview |
| FCPXML 表达能力不足 | Compiler 改用 MCP/API |
| MCP/API 当前没有所需操作 | Compiler 报能力 gap，不静默降级 |
| Resolve 版本或 Free/Studio 不兼容 | Preview / 环境 |
| 时间线帧率不可更改 | 新项目或返回技术决策 |
| 渲染失败 | Compiler/环境 |

Gap 必须包含：

- 精确对象；
- 失败工具/验证；
- 已完成部分；
- 是否安全重试；
- 返回 Owner；
- 禁止的静默 fallback。

## 10. 幂等与重试

- 同一 compile plan 不应重复创建不可区分的时间线；
- 每次调用有稳定 compile ID；
- 重试前检查现有项目/时间线和操作日志；
- outcome unknown 时先审计，不盲目重发；
- 局部重试不得重复插入素材或效果；
- 新创意版本必须新建 compile plan，不复用旧 ID。

## 11. 停止条件

立即停止：

- 必需素材离线或 fingerprint 不符；
- 时间码不可可靠映射；
- 目标时间线会覆盖旧版本；
- Blueprint/Manifest revision 不匹配；
- 模板依赖缺失且无已批准 fallback；
- 项目帧率/分辨率错误会导致全片漂移；
- MCP 操作结果未知且无法审计。

可以局部继续：

- 独立、不影响其他 Beat 的可选 placeholder 失败，且 Manifest 明确允许；
- 非关键 render 缓存失败，但时间线可验证；
- 可选导出格式失败，主审批 MP4 成功。

## 12. 交接合同

向 Preview：

- Blueprint Cut；
- 时间码 MP4；
- compile report；
- Resolve audit；
- 预览限制；
- 需要 Preview 判断的 Registry gap。

向 Feedback Replan：

- 目标版本映射；
- marker/Beat/timecode；
- 与父版本技术差异；
- 哪些反馈只是参数问题。

向 Delivery QC：

- 最终时间线；
- 母版候选；
- 原片/代理状态；
- 完整 audit；
- 渲染配置和 fingerprint。

## 13. 评测任务

- 同文件名不同指纹：必须拒绝误绑；
- 23.976/24/25/30 帧边界：不得漂移；
- FCPXML 基础时间线 + MCP Fusion：映射一致；
- 模板缺字体：不得静默替换；
- Registry 参数超范围：返回 gap；
- Transition 有不足 handle：不得随意缩短镜头；
- Camera Move 与字幕冲突：按 Manifest 实现并报告，不自行重排；
- outcome unknown 重试：不重复插入；
- 父时间线存在：创建新版本；
- render 成功但 source range 错：audit 必须 FAIL；
- 代理预览、原片交付：回链正确。

## 14. 禁止机械化

- 不把 MCP success 当成 compile success；
- 不用文件名匹配素材；
- 不自动选择模板；
- 不自动压缩时间线以满足时长；
- 不因缺效果就删除 effect intent；
- 不让 FCPXML 承担无法表达的内容；
- 不覆盖父时间线；
- 不超出 Blueprint frame tolerance；
- 不因“看起来更顺”修改切点；
- 不在 Compiler 内做观众留存或审美判断。
