# Model Router for Antigravity

Use this as an Antigravity workspace rule. Recommended activation: Manual or Model Decision. Avoid Always On unless your team wants model routing before every major agent task.

Default to Chinese output unless the user asks for English.

## Trigger

Use this rule when the user asks to choose, compare, route, or switch AI models; when a task is high risk and the current model fit must be checked; when moving between architecture, implementation, debugging, review, or visual verification; or when `/model`, model selector, speed, cost, long-context, coding, reasoning, or vision tradeoffs are central.

Do not trigger for ordinary low-risk coding unless the user explicitly asks for model routing.

## Routing Rules

1. Check whether Antigravity exposes the current model, available model list, active-model status, `/model`, or another executable model-control surface.
2. If exact available model names are visible, choose from those exact names.
3. If exact names are not visible, recommend a model class and do not invent a model name.
4. Use the strongest reasoning model for architecture, product planning, permissions, security, privacy, payment, legal, financial, production-data, or irreversible operations.
5. Use a coding-optimized model for implementation, debugging, tests, CI fixes, refactors, and repository navigation.
6. Use a model with vision/browser capability when screenshots, UI rendering, design images, or visual verification materially affect correctness.
7. Use a fast or low-cost model only for simple, low-risk summaries, formatting, or command-output explanations.
8. Re-check routing at major phase boundaries.

## Switching Boundary

Only report "switched" when Antigravity actually executes a model-switch command, a model-control tool returns success, or the UI confirms the selected model.

If `/model` is only a user-entered slash command, output the recommended selection and continue only when the current model is adequate for the task. For high-risk mismatches, stop at a safe checkpoint and ask the user to switch before substantive work continues.

## Compact Output

```text
模型路由：
- 推荐类别：最强推理模型
- 原因：任务涉及权限和生产数据，错误成本高
- 切换状态：未看到可执行切换确认；如果 /model 只能用户执行，请选择 reasoning/pro 类模型
- 下一步：切换或确认当前模型足够后再继续
```
