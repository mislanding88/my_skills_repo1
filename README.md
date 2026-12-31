# 个人通用 Agent 技能库（Personal Agent Skills）

本仓库用于集中存放个人可复用的 AI Agent 工作方法、操作范式与标准流程（SOP），涵盖**设计工作、编程开发、日常生活与通用效率**等全部领域。

> 与「个人上下文库」的分工：
> - **个人上下文库**保存“我是谁、我的审美偏好、观点与硬性要求”；
> - **本技能库**保存“具体某类事情怎么做（步骤、工具协同、核查清单）”。当模型自带能力已覆盖某技能时，直接删除对应目录即可。

## 目录结构约定

所有技能均采用通用 Agent Skill 格式（`<分类目录>/<技能名>/SKILL.md`）：

- `design/` — 设计工作相关技能（建筑、景观、PPT/WPS、CAD、3D/渲染、排版等）
- `dev/` — 编程开发、工具脚本与工程实践相关技能
- `life/` — 日常生活、个人事务、学习阅读与消费决策等相关技能
- `general/` — 跨场景通用效率与协作工作流技能

*(按需可自然新增其他简洁英文分类目录。)*

## 当前已收录技能

### design/

- [`design/arch-rendering-review/SKILL.md`](design/arch-rendering-review/SKILL.md) — 建筑效果图、实景合成与总图渲染审核及 AI 生图提示词检查清单
- [`design/cad-layout-pdf-plotting/SKILL.md`](design/cad-layout-pdf-plotting/SKILL.md) — AutoCAD/天正 DWG 布局批量打印 1:1 无白边 PDF 并核验归档
- [`design/comfyui-architecture-style-transfer/SKILL.md`](design/comfyui-architecture-style-transfer/SKILL.md) — CF 致敬系列 9 个 ComfyUI 建筑工作流、模型依赖与操作指南
- [`design/epc-arch-drawing-review/SKILL.md`](design/epc-arch-drawing-review/SKILL.md) — EPC 建筑初设图纸深度复核与投标优化
- [`design/wps-et-tender-framework/SKILL.md`](design/wps-et-tender-framework/SKILL.md) — 多专业 EPC 投标框架 Excel 重构与 WPS ET 编辑规范
- [`design/wps-ppt-workflow/SKILL.md`](design/wps-ppt-workflow/SKILL.md) — 使用 WPS MCP 新建、续做与修改 PPT 演示文稿的标准工作规范

### dev/

- [`dev/clash-antigravity-node-probe/SKILL.md`](dev/clash-antigravity-node-probe/SKILL.md) — 隔离副实例实测筛选能调用 Antigravity 模型的 Clash 节点
- [`dev/commander-codex/SKILL.md`](dev/commander-codex/SKILL.md) — Antigravity 总管指挥 Codex CLI 的派活与验收闭环
- [`dev/codebase-100x-refactor/SKILL.md`](dev/codebase-100x-refactor/SKILL.md) — 100x 提速/删一半代码/property test/隐式不变量与状态机盘点
- [`dev/ui-slop-audit/SKILL.md`](dev/ui-slop-audit/SKILL.md) — UI 冗余清理审计：删文案与视觉噪声、统一组件、多断点验证
- [`dev/codebase-security-audit/SKILL.md`](dev/codebase-security-audit/SKILL.md) — 14 类常见漏洞的代码库安全审计清单
- [`dev/deep-task-reframing/SKILL.md`](dev/deep-task-reframing/SKILL.md) — 目标复述 + 按顶尖从业者标准把任务做深
- [`dev/high-bar-iteration/SKILL.md`](dev/high-bar-iteration/SKILL.md) — 专业水准迭代：参照、粗版、挑毛病、子代理评审、决策记录
