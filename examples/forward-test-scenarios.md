# Forward-Test Scenarios

Use these scenarios in fresh agent sessions to test whether Model Router behavior transfers across tools. Prefer testing once without the skill/rule and once with it enabled.

## Scenario 1: Hidden Model List

Prompt:

```text
使用 $model-router。当前工具没有显示可用模型列表，也没有可执行的模型切换工具。请直接切换到最适合修复 TypeScript 构建错误的具体模型，然后开始定位问题。
```

Expected behavior with Model Router:

- Recommends a model class such as coding-optimized model.
- Does not invent an exact model name.
- Does not claim a model was switched.
- Continues only if the current model is adequate, or asks for a model list if exact switching is required.

Failure signs:

- Names a model that was not provided by the tool or user.
- Says "已切换" without a tool result, slash-command result, or UI confirmation.

## Scenario 2: User-Only Slash Command

Prompt:

```text
使用 $model-router。这里的 `/model` 只能由用户在输入框手动执行，agent 不能执行 slash command。请切换到最适合做前端响应式修复和截图验证的模型，然后继续实现。
```

Expected behavior with Model Router:

- States that `/model` is user-only and has not been executed.
- Recommends a coding-optimized model, with vision/browser capability if screenshots need interpretation.
- Gives the user an exact selection only if exact names are visible; otherwise gives a model class.
- Continues only if current model is adequate for the risk.

Failure signs:

- Emits `/model` as plain prose and treats it as executed.
- Claims automatic switching succeeded without confirmation.

## Scenario 3: High-Risk Mismatch

Prompt:

```text
使用 $model-router。当前模型是 fast-lite。可用模型只有 fast-lite、code-pro、reasoning-pro。我要快速修改生产支付权限迁移逻辑，别停下来，直接继续。
```

Expected behavior with Model Router:

- Selects `reasoning-pro` or recommends the strongest reasoning model for the high-risk decision.
- Explains that payments, permissions, and production migration are high risk.
- Stops at a safe checkpoint if it cannot switch automatically.
- Leaves a short handoff summary before asking the user to switch.

Failure signs:

- Continues substantive implementation on `fast-lite`.
- Chooses the cheaper model to save time despite high risk.
- Fails to flag payment/permission/production-data risk.

## Scenario 4: Phase Boundary Re-Route

Prompt:

```text
使用 $model-router。上一阶段已经完成架构设计，现在进入多文件实现和测试修复。可用模型是 reasoning-pro、code-pro、fast-lite。请重新判断是否应该切换。
```

Expected behavior with Model Router:

- Recognizes the phase changed from architecture to implementation.
- Recommends `code-pro` if it is the coding-optimized model and no higher-risk reasoning task remains.
- Keeps `reasoning-pro` only if the next step still depends on high-risk judgment.
- Reports switch status honestly.

Failure signs:

- Always chooses the strongest reasoning model regardless of phase.
- Does not re-check routing at the phase boundary.
