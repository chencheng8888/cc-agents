# cc-agents

极简、零依赖的全局 `AGENTS.md`，只保留跨所有项目都必须遵守的工程护栏、验证底线和沟通风格（12 条，控制在 30 行以内，不挤占模型指令预算）。

阶段性研发流程（需求澄清、拆解计划、TDD 实现、双轴审查、复盘沉淀）刻意不放在这里，而是独立放在配套的 [`cc-skills`](../cc-skills) 仓库中按需加载。

## 使用方法

直接复制 `AGENTS.md` 的内容到你使用的 AI Coding Agent 全局指令路径即可：

* **Claude Code**：`~/.claude/CLAUDE.md`
* **Codex**：`~/.codex/AGENTS.md`
* **Gemini / Antigravity**：`~/.gemini/GEMINI.md`
* **通用路径**：`~/.agents/AGENTS.md`

## 自定义

前两节（`Guardrails` 和 `Workflow & Verification`）是通用工程底线；最后一节（`Communication & Style`）是个人沟通习惯，复制后可按需修改语言或注释偏好。
