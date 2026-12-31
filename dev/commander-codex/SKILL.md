---
name: commander-codex
description: Antigravity 总管指挥 Codex CLI（gpt-6.3-astra）执行复杂编码与工程任务的闭环工作流。当用户说“用总管模式”“让 Codex 来干”“Antigravity 规划 + Codex 执行”或需要把重型代码实现/重构/修 Bug 委托给 Codex 并由总管验收把关时使用。
---

# 总管（Antigravity）指挥执行官（Codex CLI）工作流

核心分工：**用户只跟总管（Antigravity）对话**。总管负责“揣摩意图 + 拆解边界 + 派活 + 验收纠偏”，执行官（Codex CLI / `gpt-6.3-astra`）负责“高强度精准落地执行”，做到**无事不扰用户，达标再汇报**。

## 1. 派活前：总管对齐意图（绝不盲目派活）
1. **自动读取个人对齐底座**：优先通过 `personal-context` MCP 调用 `read_context`（必要时调用 `read_skills`），补齐用户在本场景的硬性约束、雷区和既有 SOP。
2. **需求模糊先对齐**：若任务涉及架构大改、多种方案取舍或关键需求不清，先用 2–4 个简明问题（或配合 `/grill-me`）与用户拍板，再派活。
3. **写清楚派活任务单（Brief）**：不要把用户的模糊一句话原样转发给 Codex！总管必须把任务拆成清晰的执行单，包含：
   - **明确目标与改动范围**（指明具体文件路径/模块，禁止触碰无关文件）；
   - **用户雷区与硬约束**（从 `personal-context` 提取后直接写进 Prompt，如“不要过度设计、不要另存副本、UTF-8 无 BOM”）；
   - **验收标准**（具体要跑哪些测试/命令，输出什么结果才算完成）。

## 2. Windows 下的标准调用方式（已实测防卡死、防乱码）
在 Windows PowerShell 中直接传位置参数给 `codex exec` 容易触发 `Reading additional input from stdin...` 挂起或中文引号转义错误。**必须通过 UTF-8 标准输入管道 + `-` 参数调用**：

```powershell
# 1) 复杂多行 Prompt：先写入临时 UTF-8 文件，再管道喂给 codex exec -
pwsh -NoProfile -Command "[Console]::InputEncoding = [System.Text.Encoding]::UTF8; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; Get-Content -Raw -Encoding UTF8 '<prompt_file>' | codex exec - -C '<workdir>' --sandbox workspace-write"

# 2) 只读代码审查 / 排查（禁止改文件）
pwsh -NoProfile -Command "[Console]::InputEncoding = [System.Text.Encoding]::UTF8; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; '<prompt>' | codex exec - -C '<workdir>' --sandbox read-only"
```

- **沙箱边界**：只读分析用 `--sandbox read-only`；已批准改代码用 `--sandbox workspace-write`；严禁擅自加 `--dangerously-bypass-approvals-and-sandbox`。
- **防跑偏约束**：始终在 Prompt 中明确要求 Codex `只修改指定范围内的文件，不要顺手重构无关代码，不要 git commit/push`。

## 3. 派活后：总管强制验收与打回纠偏（核心防偷懒！）
Codex 跑完退出后，**总管严禁直接复读 Codex 的汇报敷衍用户**，必须亲自完成以下验收闭环：
1. **检查实际改动**：运行 `git status -s` 与 `git diff --stat`（或读取关键改动文件），核对是否改了不该动的文件、有没有引入过度防御或多余抽象；
2. **核验运行结果**：确认最小相关检查（`typecheck` / `build` / 单元测试）确实执行并通过；
3. **对照用户雷区**：检查是否违背 `personal-context` 中的任何约束（如界面暴露内部术语、破坏原有样式、漏更新文档等）；
4. **不达标直接打回（不打扰用户）**：发现小毛病或跑偏，总管直接总结具体问题，再次调用 `codex exec -` 让 Codex 精准修好（最多连续打回 2 轮；若仍卡住或发现架构分歧，再带方案请示用户）。

## 4. 向用户精简汇报
全部验收通过后，用简明简体中文直接给用户结果：
- 完成了什么（改动文件链接）；
- Codex 执行与总管验收中跑了哪些检查及结果；
- 若有未决风险或下一步可选动作，一句话列出。
