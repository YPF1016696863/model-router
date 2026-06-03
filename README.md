# Model Router Skill / 模型路由 Skill

中文 | [English](#english)

Model Router 是一个面向 AI 编程代理的模型选择和模型切换 Skill。它用于在任务开始前或阶段切换时，根据任务难度、风险、上下文规模和工具需求，选择当前可用模型中最适合的一个，并在宿主工具支持时自动切换。

本项目默认使用中文文档和中文 reference。英文文档作为可选路径提供给英文用户。

它优先适配 Codex，也可以被 Cursor、Claude、ChatGPT、Windsurf、Roo Code、Cline 或其他 AI 工程代理使用。对不支持 Codex Skill 的平台，可以把 `SKILL.md` 和 `references/zh-CN/routing-guide.md` 作为上下文提供给模型。

关键词：模型路由、模型选择、自动切换模型、Codex Skill、Cursor、AI Agent、AI 编程、架构模型、编程模型、推理模型、长上下文、slash command、/model。

## 它解决什么问题

AI 编程任务经常混合多种阶段：

- 规划和架构需要更强推理能力。
- 编码和调试需要更强代码理解、工具调用和仓库导航能力。
- 前端和设计问题可能需要浏览器或视觉能力。
- 简单格式整理或命令输出总结不一定需要最强模型。

Model Router 的目标是在正确的时间使用正确的模型，减少模型能力不匹配导致的低质量规划、低效编码或过度消耗。

## 最简单使用方法

在 Codex、Antigravity、Cursor 等支持 agent 安装 GitHub 仓库的工具中，新建对话后直接输入：

```text
安装 https://github.com/YPF1016696863/model-router 并且告诉我使用方法
```

期望行为：

- Codex：把 `skill/model-router` 安装为 `$model-router` skill。
- Cursor：把 `integrations/cursor/model-router.mdc` 安装为 Project Rule。
- Antigravity：优先把 `integrations/antigravity/rules/model-router.md` 安装为 Workspace Rule；如果支持插件，再按 plugin 模板安装。
- 安装完成后，agent 应该告诉你如何调用、如何验证，以及它是否具备真实模型切换能力。

如果当前工具不能直接从 GitHub 安装，请使用下面的手动或本地仓库安装方式。

## 它能做什么

1. 分析当前用户请求属于什么任务阶段。
2. 判断任务风险、上下文规模和工具需求。
3. 获取或推断当前可用模型列表。
4. 对候选模型按推理、编程、长上下文、视觉/工具、速度和成本评分。
5. 选择最适合当前阶段的具体模型或模型类别。
6. 如果宿主支持可执行 `/model` 或模型切换工具，自动切换。
7. 如果 `/model` 只能由用户手动触发，输出精确推荐和命令。
8. 在架构到编码、编码到审查、调试到实现等阶段边界重新路由。

## 重要边界

这个 Skill 不能给宿主工具增加不存在的权限。

- 如果 Codex、Cursor 或其他工具允许 agent 执行 `/model`，它可以自动发现和选择模型。
- 如果 `/model` 只能由用户在输入框触发，它会输出推荐模型或命令，让用户手动切换。
- 如果运行环境没有暴露可用模型列表，它只推荐模型类别，不编造具体模型名。
- 它不会假装已经切换模型，除非有真实工具结果、slash-command 结果或 UI 确认。

## 目录结构

```text
model-router/
  README.md
  LICENSE
  CONTRIBUTING.md
  .gitignore
  integrations/
    install.md
    compatibility-matrix.md
    codex/
      install.md
    cursor/
      install.md
      model-router.mdc
    antigravity/
      install.md
      rules/
        model-router.md
      plugin/
        plugin.json
  skill/
    model-router/
      SKILL.md
      agents/
        openai.yaml
      references/
        zh-CN/
          routing-guide.md
        en/
          routing-guide.md
  examples/
    architecture-task-example.md
    coding-task-example.md
    frontend-task-example.md
    forward-test-scenarios.md
```

## Codex 使用方式

最简单方式：在 Codex 新对话中粘贴：

```text
安装 https://github.com/YPF1016696863/model-router 并且告诉我使用方法
```

如果已经打开了本仓库，也可以使用本地安装提示：

```text
请安装当前仓库的 Model Router skill：把 `skill/model-router` 复制到 Codex skills 目录 `model-router` 下；如果设置了 `CODEX_HOME`，目标是 `$CODEX_HOME/skills/model-router`，否则是 `~/.codex/skills/model-router`。复制后请运行可用的 skill 校验命令并报告安装路径和校验结果，不要修改 secrets，不要提交 git。
```

手动方式：把这个目录中的 skill 文件夹复制到 Codex skills 目录：

```text
skill/model-router
```

然后在对话中调用：

```text
使用 $model-router。
请先分析当前任务适合哪个模型。
如果当前环境支持 /model 或模型切换工具，请自动选择并切换。
如果不支持，请告诉我应该切换到哪个具体模型或模型类别。
```

也可以用于具体任务：

```text
使用 $model-router，然后帮我规划这个 SaaS 项目的架构。先不要写代码。
```

```text
使用 $model-router，然后修复这个仓库里的 TypeScript 构建错误。
```

## Cursor / Claude / ChatGPT 等平台使用方式

Cursor 推荐使用 Project Rule：

最简单方式是在 Cursor Agent 中粘贴：

```text
安装 https://github.com/YPF1016696863/model-router 并且告诉我使用方法
```

如果已经打开了本仓库，也可以使用本地安装提示：

```text
请安装当前仓库的 Model Router Cursor 规则：创建 `.cursor/rules` 目录，把 `integrations/cursor/model-router.mdc` 复制为 `.cursor/rules/model-router.mdc`，保持 `alwaysApply: false`，不要改业务代码、secrets 或 git 提交。完成后请报告安装路径，并说明它应作为 Agent Requested 或手动规则使用。
```

Antigravity 推荐先使用 Workspace Rule：

最简单方式是在 Antigravity Agent 中粘贴：

```text
安装 https://github.com/YPF1016696863/model-router 并且告诉我使用方法
```

如果已经打开了本仓库，也可以使用本地安装提示：

```text
请安装当前仓库的 Model Router 到 Antigravity 工作区规则：创建 `.agents/rules` 目录，把 `integrations/antigravity/rules/model-router.md` 复制为 `.agents/rules/model-router.md`。如果当前 Antigravity 支持插件目录，也请说明如何把 `skill/model-router` 复制到插件的 `skills/model-router`，并把 `integrations/antigravity/plugin/plugin.json` 作为 manifest 使用。不要改业务代码、secrets 或 git 提交；完成后报告安装路径。
```

如果平台不支持 Codex Skill：

1. 把 `skill/model-router/SKILL.md` 发给模型。
2. 附加 `skill/model-router/references/zh-CN/routing-guide.md`。
3. 要求模型先检查是否能执行 `/model` 或读取可用模型列表。
4. 如果可以执行模型切换，就自动切换；否则输出推荐模型。

示例：

```text
请遵守我附上的 Model Router workflow。
先根据我的任务判断应该使用哪个当前可用模型。
如果你可以执行 /model，请使用它列出并选择模型。
如果你不能执行 /model，请告诉我应该手动选择哪个模型。
```

## 推荐使用方式

在复杂任务前先单独路由：

```text
使用 $model-router。
这是一个架构规划任务，请先选择模型，再继续执行。
```

在阶段切换时重新路由：

```text
现在架构已经确定，接下来进入编码实现。
使用 $model-router 重新判断是否应该切换到编程模型。
```

在高风险任务前要求暂停：

```text
使用 $model-router。
这个任务涉及权限和生产数据，请先判断当前模型是否足够。
如果不适合，请先停下来告诉我应该切换到哪个模型。
```

## 示例

- [架构任务示例](examples/architecture-task-example.md)
- [编码任务示例](examples/coding-task-example.md)
- [前端任务示例](examples/frontend-task-example.md)
- [Forward-test 场景](examples/forward-test-scenarios.md)

## 集成文档

- [跨工具一键安装提示](integrations/install.md)
- [兼容矩阵](integrations/compatibility-matrix.md)
- [Codex 安装说明](integrations/codex/install.md)
- [Cursor 安装说明](integrations/cursor/install.md)
- [Antigravity 安装说明](integrations/antigravity/install.md)

## 跨平台说明

Codex 可以直接安装并加载这个 Skill。

其他 AI 工具也可以使用，只要给模型提供：

- `SKILL.md` 作为主流程规则。
- `references/zh-CN/routing-guide.md` 作为模型选择矩阵。
- 当前工具可用模型列表，或允许模型调用 `/model`。
- 用户当前任务。

英文用户可以改用 `references/en/routing-guide.md`。

## 发布到 GitHub

这个仓库可以作为公开 Skill 仓库发布。发布前建议：

1. 检查 `skill/model-router/SKILL.md` 是否通过 Codex Skill 校验。
2. 检查 README、CONTRIBUTING、examples 是否没有私有信息。
3. 初始化 git 仓库并添加远程公开仓库。
4. 提交后推送到 GitHub。

## License

MIT License. See [LICENSE](LICENSE).

## Contributing

欢迎贡献。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，了解贡献范围、双语 reference 规则、验证要求和 PR checklist。

---

# English

Model Router is a reusable model-selection and model-switching skill for AI coding agents. It chooses the best currently available model before a task starts or when the task moves into a new phase.

It is designed for Codex, but the workflow can also be used with Cursor, Claude, ChatGPT, Windsurf, Roo Code, Cline, or other AI engineering agents by providing the `SKILL.md` and routing guide as context.

## What It Does

Use this skill to:

- classify the task phase and risk;
- inspect or infer the available model list;
- score candidates for reasoning, coding, long context, tool/vision support, speed, and cost;
- select the best exact model or model class;
- switch automatically when the host supports executable `/model` or another switching tool;
- provide a manual recommendation when switching is user-only.

## Quick Start for Codex

Paste this into a new Codex conversation:

```text
Install https://github.com/YPF1016696863/model-router and tell me how to use it.
```

Then invoke it:

```text
Use $model-router to inspect the available models, choose the best one for this task, and switch if the host allows it.
```

## Quick Start for Other Agents

Paste this into a new agent conversation:

```text
Install https://github.com/YPF1016696863/model-router and tell me how to use it.
```

If your agent platform cannot install from GitHub directly:

1. Paste or attach `skill/model-router/SKILL.md`.
2. Attach `skill/model-router/references/en/routing-guide.md`.
3. Tell the agent to check whether it can execute `/model` or inspect the available model list.
4. Let it switch automatically when possible, or recommend a manual choice when switching is user-only.

## Examples

- [Architecture task example](examples/architecture-task-example.md)
- [Coding task example](examples/coding-task-example.md)
- [Frontend task example](examples/frontend-task-example.md)
