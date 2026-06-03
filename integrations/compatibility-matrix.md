# Compatibility Matrix

Last reviewed: 2026-06-03.

This matrix describes practical integration levels for Model Router. Always verify against your installed tool version because model controls and slash-command behavior can change.

| Capability | Codex | Cursor | Antigravity |
| --- | --- | --- | --- |
| Native skill package | Yes. Install `skill/model-router` into the Codex skills directory and invoke `$model-router`. | Not as a Codex-style skill by default. Use Cursor rules instead. | Partial. Antigravity CLI plugins can stage skills when supported; workspace rules are the simpler path. |
| Rule loading | Via skills and project instructions such as `AGENTS.md`. | Yes. Use `.cursor/rules/model-router.mdc`, User Rules, or `AGENTS.md`. | Yes. Use `.agents/rules/model-router.md`, `AGENTS.md`, or `GEMINI.md` depending on your setup. |
| Automatic model switching | Only when Codex exposes a real model-switching tool or executable slash-command interface. Otherwise advisory. | Possible in CLI surfaces that expose executable `/model`; IDE model dropdown is typically user-controlled. Do not assume Agent can switch. | Possible only when the CLI or host exposes executable `/model` or another model-control surface. Otherwise advisory. |
| Manual model switching | Yes, through the host model selector or user-entered command when available. | Yes, through model dropdown or CLI model command when available. | Yes, through `/model` or UI/CLI model controls when available. |
| Model list discovery | Tool metadata, visible selector state, executable `/model`, or user-provided list. | Cursor model selector, CLI model listing, visible UI, or user-provided list. | `/model`, status/model metadata, visible UI, or user-provided list. |
| Recommended install file | `integrations/codex/install.md` | `integrations/cursor/install.md` | `integrations/antigravity/install.md` |
| Best activation mode | Explicit `$model-router` or implicit skill activation for routing-specific prompts. | Agent Requested or manual rule. Avoid Always. | Manual or Model Decision. Avoid Always unless model routing is team policy. |

## Interpretation

- **Automatic** means the agent receives a real execution result or UI state proving the model changed.
- **Manual** means the agent recommends the exact model or model class and the user changes it.
- **Advisory** means exact model names or switch controls are unavailable, so the agent recommends a model class and proceeds only when safe.

## Cross-Tool Baseline

For all tools:

- Do not invent exact model names.
- Do not report "switched" without a real switch result.
- Do not continue high-risk work on a materially mismatched weak model just to save time.
- Keep model routing concise for low-risk work.
