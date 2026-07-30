# 架构决策记录-0005：项目技能存放在 `.agents/skills`

- 状态：已接受
- 日期：2026-07-28

## 背景

项目专用技能需要随仓库版本化并由 Codex 在仓库范围发现。项目根 `skills/` 只有在插件清单显式引用时才是插件包装目录。

## 决定

项目技能源码存放在 `.agents/skills/<skill-name>/SKILL.md`。技能是否可用于生产由仓库外层的独立验证记录决定，不由目录存在、文件名或技能 YAML 自行声明。

## 后果

- 技能与项目合同可以同仓审查和版本化。
- 未绑定精确修订、合同、模型和评测证据的技能不得用于生产项目。
- 若未来打包成插件，再建立独立插件清单和包装结构。

## 关联规范

- `AGENTS.md`
- `docs/plans/IMPLEMENTATION_PLAN.md`
- `docs/quality/QA_EVIDENCE_CONTRACT.md`
