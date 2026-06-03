# 贡献指南

感谢你考虑为 Model Router / 模型路由 Skill 做贡献。

本项目默认使用中文说明，同时保留英文内容，方便 Codex、Cursor、Claude、ChatGPT、Windsurf、Roo Code、Cline 等平台用户使用。

## 贡献范围

这个仓库包含一个可复用的 AI 编程代理 Skill，用于根据任务类型、难度和风险选择或切换模型。

欢迎贡献：

- 更清晰的模型选择规则。
- 面向 Codex、Cursor 或其他工具的 `/model` 使用说明。
- 新的模型能力映射规则。
- 更好的中英文 routing guide。
- 面向架构、编码、调试、前端、审查等任务的新示例。
- 验证场景和 forward test 记录。
- metadata 或链接修复。

不建议贡献：

- 私有模型账号信息、密钥、组织内部模型列表或付费计划细节。
- 声称可以绕过宿主工具权限自动切换模型的说明。
- 把具体商业平台的临时模型名写死为永久规则。
- 鼓励在高风险任务中为了速度或成本降级模型。
- 把大量细节塞进 `SKILL.md`，导致主入口难以检索和执行。

## 语言规则

- 中文 reference 文件位于 `skill/model-router/references/zh-CN/`。
- 英文 reference 文件位于 `skill/model-router/references/en/`。
- 修改 routing guide 时，原则上需要同步更新中英文两个版本。
- README 应保持中文默认，并保留英文用户入口。
- examples 应默认中文，必要时提供英文请求或英文摘要。

## 写作风格

- `SKILL.md` 应保持简短、流程化、可执行。
- 长解释、路由矩阵和示例应放入 `references/` 或 `examples/`。
- 明确区分自动模式、辅助模式和建议模式。
- 不要假装模型已经切换，除非有真实工具、slash command 或 UI 确认。
- 使用普通 Markdown，避免依赖复杂渲染。

## 提交前验证

提交 PR 前请尽量完成：

1. 检查所有被引用的文件都存在。
2. 搜索未完成占位标记、内部仓库名、真实账号或私有模型名。
3. 确认中英文 references 主题保持一致。
4. 如果修改了路由逻辑，至少用一个真实任务 prompt 做 forward test。
5. 如果环境允许，运行 Codex Skill 校验脚本。
6. 确认示例不会误导用户以为 skill 可以绕过宿主工具权限。

## PR Checklist

- [ ] 改动是通用的，不只服务某一个私有环境。
- [ ] `SKILL.md` 仍然简洁。
- [ ] 长内容已放入 `references/` 或 `examples/`。
- [ ] 中文和英文 reference 已同步。
- [ ] examples 默认中文，且不包含真实敏感数据。
- [ ] 自动切换能力边界描述准确。
- [ ] PR 描述中包含验证说明。

---

# Contributing

Thank you for considering a contribution to Model Router.

This repository is Chinese-default and English-friendly. It provides a reusable AI-agent workflow skill for model selection and model switching based on task type, difficulty, risk, and available host controls.

## Scope

Useful contributions include clearer routing rules, better `/model` guidance for Codex or Cursor, improved model capability mapping, bilingual routing guide updates, examples for different task types, validation scenarios, forward-test reports, and metadata fixes.

Avoid contributions that add private account information, secrets, internal model lists, temporary platform-specific model names as permanent rules, claims that bypass host permissions, or excessive detail inside `SKILL.md` that belongs in references.

## Language Policy

- Chinese reference files live under `skill/model-router/references/zh-CN/`.
- English reference files live under `skill/model-router/references/en/`.
- Update both language versions when changing routing guidance.
- README should remain Chinese-default with an English section.
- Examples should be Chinese-default and may include English request snippets or summaries.

## Validation Before Pull Request

Before opening a PR:

1. Check that all referenced files exist.
2. Search for leftover placeholder markers or private names.
3. Confirm English and Chinese references are both updated.
4. Run the Codex skill validation script when your environment supports it.
5. Forward-test the skill on at least one realistic task prompt when changing workflow logic.
