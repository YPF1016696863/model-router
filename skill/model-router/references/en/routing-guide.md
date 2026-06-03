# Model Routing Guide

## Goal

Before starting a task or entering a new phase, decide which currently available model should handle the work. Switch only when the runtime exposes a real model-switching capability. If no switch capability exists, recommend the right model without pretending the switch happened.

## Capability Detection

First determine whether the host lets the agent inspect and switch models:

1. Check for runtime metadata, current-model state, available-model lists, model-switching functions, or model selector tools.
2. If the host supports executable slash commands, use `/model` or the equivalent command to list and switch models.
3. If `/model` only accepts user input, output the exact recommended model or command for the user to run.
4. If no available model list is visible, output a model class instead of inventing a specific model name.

For Codex, Cursor, or any other tool that supports `/model`, treat `/model` as the preferred model discovery and switching entry point. Confirm whether the slash command is executable by the agent or user-only.

## Decision Algorithm

1. Identify the phase: planning, architecture, coding, debugging, review, frontend/UI, data work, high-risk analysis, or simple operation.
2. Collect candidates: prefer tool metadata or `/model` output, then visible selectors or user-provided model lists.
3. Assess risk: security, privacy, finance, legal, production data, irreversible actions, broad code changes, or user-visible behavior.
4. Assess context size: large repo, long documents, conversation history, logs, or design files.
5. Assess tool needs: browser, vision, terminal, GitHub, Figma, database, deployment platform.
6. Score candidates for reasoning, coding, long context, tool/vision support, speed, cost, and risk fit.
7. Select the best exact available model; if exact names cannot be confirmed, select a model class.
8. If an executable model-switching tool or slash command exists, switch at a safe checkpoint. Otherwise, recommend the model and say whether manual switching is worth it.

## Candidate Scoring

Weight candidates by task, not by a fixed favorite model:

| Scoring factor | Best for | Suggested weight |
| --- | --- | --- |
| Reasoning strength | Architecture, planning, PRDs, security, privacy, high-risk judgment, model routing itself | High |
| Coding strength | Multi-file implementation, refactors, debugging, tests, CI fixes | High |
| Long context | Large repos, long logs, long documents, cross-module analysis | High |
| Tool/vision support | Browser verification, screenshots, design files, image input, Figma | Medium to high |
| Speed | Short answers, formatting, low-risk small edits | Medium to high |
| Cost | Simple batch tasks or low-risk repeated tasks | Medium |
| Current-model continuity | Current model is adequate and the task is low-risk | Medium |

Selection rules:

- High-risk tasks must satisfy reasoning and verification needs first.
- Coding tasks must satisfy coding strength, stable tool use, and context handling first.
- Frontend tasks must satisfy coding strength first; require vision when screenshots or design images matter.
- Simple tasks should avoid frequent switching when the current model is adequate.
- If two models are close, prefer the model that best fits the current phase over the generically strongest model.

## Routing Matrix

| Task type | Recommended model class | Reason |
| --- | --- | --- |
| Product planning, PRD, architecture, data model, API contract | Strongest reasoning model | Requires abstract constraints, boundaries, long-term impact, and tradeoffs |
| Security, privacy, permissions, payments, production data, legal/financial judgment | Strongest reasoning model + explicit verification | Error cost is high; do not downgrade for speed |
| Multi-file coding, refactors, tests, debugging, CI fixes | Coding-optimized model | Requires stable code reading, editing, tool use, and log interpretation |
| Frontend/UI implementation, browser verification, screenshot issues | Coding-optimized model; add vision when images matter | Requires implementation plus rendered feedback |
| Simple single-file edits, formatting, command-output summaries | Fast/efficient model | Low-risk work does not require maximum reasoning |
| Large repos, long logs, long documents, cross-module reading | Strong long-context model | Preserve context reliability first, then optimize for reasoning or coding |
| Model selection itself, task decomposition, agent orchestration | Strongest reasoning model | Routing errors amplify downstream cost |

## Model Name Mapping

Prefer exact model names visible in the model selector, tool metadata, or a user-provided model list. Do not invent model names.

If only labels are visible:

- Labels containing `pro`, `reasoning`, `thinking`, or the highest version number usually map to reasoning models.
- Labels containing `codex`, `code`, or `coder` usually map to coding models.
- Labels containing `mini`, `fast`, or `lite` usually map to fast/efficient models.
- Use vision/image/multimodal models for image or screenshot understanding only when that capability is explicit.

If names are ambiguous, output a model class instead of forcing a specific name.

## Switching Rules

- If the runtime provides an explicit model-switching tool, call it before work starts or at phase boundaries.
- If the runtime lets the agent execute `/model`, use `/model` to discover candidates and select the best model.
- If `/model` is user-only, tell the user the exact recommended model/class and provide the command or picker choice.
- If no switching tool exists, tell the user which model class or exact model is recommended and why.
- If the current model is adequate for a low-risk task, continue instead of blocking on a cosmetic switch.
- If the current model is materially mismatched for high-risk work, stop at a safe checkpoint and recommend switching before continuing.

## Automation Modes

- **Automatic mode**: The host exposes a model-switching tool or lets the agent execute `/model`. Select and switch to the best exact model, then continue.
- **Assisted mode**: The host has `/model`, but only the user can trigger it. Output the recommended model and command; pause only when the current model is materially mismatched.
- **Advisory mode**: Exact model names are unavailable. Output the model class; continue for low-risk work, or ask for the model list/manual switch for high-risk work.

## Output Templates

For simple tasks:

```text
Model routing: this task fits a coding-optimized model. If a Codex/code model is available, select it. If the current model is already adequate, continue without switching.
```

For complex or high-risk tasks:

```text
Model routing:
- Selected model: strongest currently available reasoning model
- Recommended class: strongest reasoning model
- Reason: this task involves architecture boundaries and long-term tradeoffs
- Switch status: automatically switch if `/model` is executable; if user-only, run `/model` and select that model
- Next action: after the switch, continue with architecture judgment before implementation planning
```

## Handoff Summary

When manual switching is needed, leave a handoff summary first:

- Current goal
- Files or context already inspected
- Files changed
- Commands run
- Current conclusions
- Open questions
- Next action

This lets the next model continue from the actual state instead of reconstructing it from scratch.
