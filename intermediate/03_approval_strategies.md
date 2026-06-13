# Level 2: Intermediate - 03. Approval Strategies

## Fine-tuning the Feedback Loop
By default, geminiCLI asks for permission before every "write" action. Depending on your task, this might be too slow or too risky. You can change this behavior using `--approval-mode`.

## The Four Modes

### 1. `default`
- **Behavior**: Asks for permission for any file edit or shell command.
- **When to use**: Your daily driver for most coding tasks.

### 2. `plan` (Read-Only)
- **Behavior**: The agent can read files and search, but it is strictly forbidden from making changes.
- **When to use**: High-stakes research, understanding a new codebase, or when you want a "second opinion" without any risk.

### 3. `auto_edit`
- **Behavior**: Automatically approves most code edits (replaces, file creations) but still asks for permission before running shell commands.
- **When to use**: When you trust the agent's coding ability and want to move fast on refactoring tasks.

### 4. `yolo`
- **Behavior**: Automatically approves **everything**, including `rm -rf` and complex shell scripts.
- **When to use**: NEVER, unless you are in a temporary, disposable sandbox or containerized environment. This mode is designed for full automation where human intervention is impossible.

## Setting the Mode
You can set the mode via command line flag:
```bash
gemini --approval-mode plan
```

## The "YOLO" Flag
Note that `--yolo` is a legacy shortcut for `--approval-mode yolo`. It is kept for speed of typing but carries the same warnings.
