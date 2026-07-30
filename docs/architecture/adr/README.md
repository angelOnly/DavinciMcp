# 架构决策索引

本页只负责导航，不替代 ADR 正文。`已接受` 表示决定仍约束目标设计和后续实施，不表示当前代码已经实现；当前事实仍以 [ARCHITECTURE.md](../ARCHITECTURE.md) 为准。反转决定时新增替代 ADR，并在此更新替代关系，不把原 ADR 无痕改成相反含义。

当前索引中，以下 13 项决定均为已接受，尚无 ADR 被替代。

| ADR | 主题 | 当前有效性 | 替代关系 |
| --- | --- | --- | --- |
| [ADR-0001](ADR-0001-local-web-project-console.md) | 本地网页作为项目提交、审核和反馈入口 | 已接受 | 无 |
| [ADR-0002](ADR-0002-skill-judgment-service-evidence.md) | 技能拥有专业判断，公共服务拥有证据脚本 | 已接受 | 无 |
| [ADR-0003](ADR-0003-davinci-preview-approval-surface.md) | 以 DaVinci 可播放预览承载蓝图审核 | 已接受 | 无 |
| [ADR-0004](ADR-0004-immutable-unlimited-revisions.md) | 不可变版本与不限次数反馈 | 已接受 | 无 |
| [ADR-0005](ADR-0005-repository-skill-location.md) | 项目技能版本化在 `.agents/skills/` | 已接受 | 无 |
| [ADR-0006](ADR-0006-stage-aware-review-return.md) | 重规划责任与用户审核返回载体分离 | 已接受 | 无 |
| [ADR-0007](ADR-0007-capability-registry-routing.md) | 能力目录只证明实现边界并服务绑定 | 已接受 | 无 |
| [ADR-0008](ADR-0008-safe-resolve-writes-and-conformance.md) | Resolve 版本化写入、结果未知对账与独立验证 | 已接受 | 无 |
| [ADR-0009](ADR-0009-logical-assets-and-media-revisions.md) | 逻辑素材与物理文件修订分离 | 已接受 | 无 |
| [ADR-0010](ADR-0010-read-only-evidence-access.md) | 通过只读接口向专业判断提供媒体证据 | 已接受 | 无 |
| [ADR-0011](ADR-0011-technical-gates-professional-review-user-acceptance.md) | 技术硬门、专业风险审片与用户接受分离 | 已接受 | 无 |
| [ADR-0012](ADR-0012-artifact-runtime-validation-separation.md) | 正式产物与运行、验证、阻断和用户决定分离 | 已接受 | 无 |
| [ADR-0013](ADR-0013-demand-activated-professional-domains.md) | 专业责任域按待解决决定激活，不采用固定全量管线 | 已接受 | 无 |
