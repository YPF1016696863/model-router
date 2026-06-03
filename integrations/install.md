# Cross-Tool Install Prompts

These prompts let the current tool's agent install the local Model Router files directly when it has filesystem write access.

## Codex

```text
请安装当前仓库的 Model Router skill：把 `skill/model-router` 复制到 Codex skills 目录 `model-router` 下；如果设置了 `CODEX_HOME`，目标是 `$CODEX_HOME/skills/model-router`，否则是 `~/.codex/skills/model-router`。复制后请运行可用的 skill 校验命令并报告安装路径和校验结果，不要修改 secrets，不要提交 git。
```

## Cursor

```text
请安装当前仓库的 Model Router Cursor 规则：创建 `.cursor/rules` 目录，把 `integrations/cursor/model-router.mdc` 复制为 `.cursor/rules/model-router.mdc`，保持 `alwaysApply: false`，不要改业务代码、secrets 或 git 提交。完成后请报告安装路径，并说明它应作为 Agent Requested 或手动规则使用。
```

## Antigravity

```text
请安装当前仓库的 Model Router 到 Antigravity 工作区规则：创建 `.agents/rules` 目录，把 `integrations/antigravity/rules/model-router.md` 复制为 `.agents/rules/model-router.md`。如果当前 Antigravity 支持插件目录，也请说明如何把 `skill/model-router` 复制到插件的 `skills/model-router`，并把 `integrations/antigravity/plugin/plugin.json` 作为 manifest 使用。不要改业务代码、secrets 或 git 提交；完成后报告安装路径。
```

## Boundaries

- These prompts install files only; they do not grant model-switching permissions.
- The agent must not claim `/model` ran unless the host actually executed it.
- If the tool blocks filesystem writes, use the manual commands in each tool-specific install page.
