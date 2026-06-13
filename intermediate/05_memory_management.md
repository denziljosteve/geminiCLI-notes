# Level 2: Intermediate - 05. Long-term Memory (MEMORY.md)

## What is MEMORY.md?
While `GEMINI.md` is for team-wide project rules, `MEMORY.md` is for the agent's **personal observations** about the project and your workspace. It is part of the "Auto-Memory" feature.

## Location
Unlike `GEMINI.md`, which you commit to Git, `MEMORY.md` is typically stored in the agent's private data folder:
`~/.gemini/tmp/<project_hash>/memory/MEMORY.md`

## How it Works
The agent uses a specialized tool to write "notes" to itself. These might include:
- "The user prefers the `--no-verify` flag when committing."
- "The `dev` database is currently down; use the `mock` service instead."
- "Last time we worked on the login flow, we found a bug in the session cookie handling."

## Managing Memory
You don't usually need to edit this file manually, but you can influence it by telling the agent:
- "Remember that we use port 8080 for the backend."
- "Forget what I said about the database password; I've updated it."

## Privacy and Safety
- **Secrets**: geminiCLI is trained to avoid saving API keys or passwords to memory.
- **Scope**: Memory is project-specific. What the agent learns about Project A won't leak into Project B.

## The `/memory reload` Command
If you suspect the agent has "forgotten" a piece of persistent information, or if you've manually edited the memory files, use `/memory reload` to refresh its state.
