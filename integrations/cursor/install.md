# Cursor Install

Install Model Router as a Cursor Project Rule.

## Simplest Agent Install

Paste this into Cursor Agent while the repository is open:

```text
请安装当前仓库的 Model Router Cursor 规则：创建 `.cursor/rules` 目录，把 `integrations/cursor/model-router.mdc` 复制为 `.cursor/rules/model-router.mdc`，保持 `alwaysApply: false`，不要改业务代码、secrets 或 git 提交。完成后请报告安装路径，并说明它应作为 Agent Requested 或手动规则使用。
```

## Manual Install

From the repository root:

```powershell
New-Item -ItemType Directory -Force -Path ".\.cursor\rules" | Out-Null
Copy-Item -Force -LiteralPath ".\integrations\cursor\model-router.mdc" -Destination ".\.cursor\rules\model-router.mdc"
```

## Usage

In Cursor, invoke the rule manually or let Agent Requested matching apply it:

```text
使用 Model Router 规则。请先判断这个任务是否需要切换模型；如果不能真实切换，请只给出推荐。
```

Expected behavior:

- It should not trigger for every ordinary coding request.
- It should not invent exact model names.
- It should not treat plain `/model` text as an executed switch.
