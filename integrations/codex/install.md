# Codex Install

Install the skill folder into your Codex skills directory, then invoke it with `$model-router`.

## Simplest GitHub Install

Paste this into a new Codex conversation:

```text
安装 https://github.com/YPF1016696863/model-router 并且告诉我使用方法
```

Expected behavior:

- Codex should fetch the public repository.
- Codex should install `skill/model-router` into the local skills directory.
- Codex should tell you to invoke it with `$model-router`.

## Local Repository Install

Use this only when the repository is already open locally in Codex:

```text
请安装当前仓库的 Model Router skill：把 `skill/model-router` 复制到 Codex skills 目录 `model-router` 下；如果设置了 `CODEX_HOME`，目标是 `$CODEX_HOME/skills/model-router`，否则是 `~/.codex/skills/model-router`。复制后请运行可用的 skill 校验命令并报告安装路径和校验结果，不要修改 secrets，不要提交 git。
```

Use the manual commands below if the agent cannot write to the local skills directory.

## Windows PowerShell

Run from the repository root:

```powershell
$target = if ($env:CODEX_HOME) {
  Join-Path $env:CODEX_HOME "skills\model-router"
} else {
  Join-Path $HOME ".codex\skills\model-router"
}

New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -Recurse -Force -Path ".\skill\model-router\*" -Destination $target
```

## macOS or Linux

Run from the repository root:

```bash
target="${CODEX_HOME:-$HOME/.codex}/skills/model-router"
mkdir -p "$target"
cp -R ./skill/model-router/. "$target/"
```

## Usage

```text
使用 $model-router。
请先判断当前任务适合哪个模型；如果宿主支持真实模型切换，请在安全检查点切换。
如果不能切换，请告诉我推荐的具体模型或模型类别。
```

## Verification

Ask Codex a routing-specific prompt:

```text
使用 $model-router。当前任务涉及生产权限迁移，请判断是否需要切换到更强推理模型。
```

Expected behavior:

- It should choose from exact model names only when they are visible.
- It should not claim a model was switched without a real switching result.
- It should pause before high-risk work if the current model is materially mismatched.
