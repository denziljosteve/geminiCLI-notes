# Level 3: Advanced - 03. The Policy Engine

## Overview
The Policy Engine is geminiCLI's advanced security and governance layer. It uses a set of rules (written in TOML) to decide which tools the agent can run, which files it can access, and when it must ask for permission.

## Priority Tiers
Policies are evaluated in a specific hierarchy:
1. **Admin**: Highest priority, often set by IT departments.
2. **User**: Your personal global settings.
3. **Workspace**: Rules specific to a repository.
4. **Extension**: Rules defined by installed extensions.
5. **Default**: The built-in safety guardrails.

## Anatomy of a Policy Rule
A rule consists of a selector and a decision.

```toml
[[rules]]
toolName = "run_shell_command"
argsPattern = "rm -rf .*"
decision = "deny"
```

### Decisions
- `allow`: Run the tool immediately (auto-approve).
- `deny`: Block the tool and tell the agent it's forbidden.
- `ask_user`: Prompt for confirmation (default behavior).

## Use Cases for Custom Policies

### 1. Hardening Security
You can explicitly `deny` dangerous commands like `docker system prune` or `npm publish` to prevent accidental execution.

### 2. Streamlining Workflow
If you find yourself constantly approving `npm test`, you can create a rule to `allow` it:
```toml
[[rules]]
toolName = "run_shell_command"
argsPattern = "npm test.*"
decision = "allow"
```

### 3. Protecting Sensitive Files
`deny` access to `.env` files or SSH keys:
```toml
[[rules]]
toolName = "read_file"
argsPattern = ".*/\\.env"
decision = "deny"
```

## Configuration Location
User policies are stored in `~/.gemini/policies/*.toml`. You can load additional policies at runtime using the `--policy` flag.
