# Level 1: Beginner - 03. Basic Slash Commands

## What are Slash Commands?
Slash commands are built-in shortcuts that control the geminiCLI session itself rather than the code you are working on. They are executed within the interactive REPL.

## Essential Commands

### `/help`
Displays a comprehensive list of all available slash commands and their descriptions. This is your primary resource if you forget a command.

### `/quit`
Exits the current session cleanly. All history is saved automatically so you can resume later.

### `/compact`
Over time, long conversations can consume a large amount of "context window" (the agent's memory). Use `/compact` to summarize the history so far, freeing up tokens for more complex tasks without losing the overall context.

### `/skills list`
Shows which specialized skills are currently active in your session.

### `/memory reload`
Forces the agent to re-read your `GEMINI.md` and `MEMORY.md` files. Use this if you've made manual changes to these files and want the agent to notice them immediately.

## Tips for Efficiency
- You can usually type just the first few letters (e.g., `/h` for `/help`) if it's unambiguous.
- Use `/compact` every 20-30 turns during long debugging sessions to keep the agent's performance snappy.
