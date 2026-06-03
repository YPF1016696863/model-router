# Antigravity Install

Install Model Router as an Antigravity workspace rule, or stage it as a CLI plugin when your Antigravity setup supports plugins.

## Simplest Agent Install

Paste this into Antigravity Agent while the repository is open:

```text
请安装当前仓库的 Model Router 到 Antigravity 工作区规则：创建 `.agents/rules` 目录，把 `integrations/antigravity/rules/model-router.md` 复制为 `.agents/rules/model-router.md`。如果当前 Antigravity 支持插件目录，也请说明如何把 `skill/model-router` 复制到插件的 `skills/model-router`，并把 `integrations/antigravity/plugin/plugin.json` 作为 manifest 使用。不要改业务代码、secrets 或 git 提交；完成后报告安装路径。
```

Use the workspace rule path first. Plugin staging varies by Antigravity CLI version and local configuration.

## Manual Workspace Rule Install

From the repository root:

```powershell
New-Item -ItemType Directory -Force -Path ".\.agents\rules" | Out-Null
Copy-Item -Force -LiteralPath ".\integrations\antigravity\rules\model-router.md" -Destination ".\.agents\rules\model-router.md"
```

Recommended activation: Manual or Model Decision.

## Manual Plugin Staging Template

If your Antigravity CLI supports local plugins, stage a plugin folder with this shape:

```text
model-router/
  plugin.json
  rules/
    model-router.md
  skills/
    model-router/
      SKILL.md
      agents/
        openai.yaml
      references/
        zh-CN/
          routing-guide.md
        en/
          routing-guide.md
```

Copy:

- `integrations/antigravity/plugin/plugin.json` to `plugin.json`
- `integrations/antigravity/rules/model-router.md` to `rules/model-router.md`
- `skill/model-router` to `skills/model-router`

## Usage

```text
使用 Model Router 规则。当前任务涉及生产权限和支付逻辑，请先判断当前模型是否足够；如果 `/model` 只能由用户执行，请给出手动选择建议。
```
