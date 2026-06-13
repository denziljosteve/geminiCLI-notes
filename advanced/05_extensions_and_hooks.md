# Level 3: Advanced - 05. Extensions & Hooks

## Extensions: The Complete Package
While a Skill adds "knowledge," an Extension adds "capabilities." An extension can bundle:
- Multiple Skills.
- MCP Servers.
- Custom Slash Commands.
- Lifecycle Hooks.

## Managing Extensions
- `gemini extensions install <git-url>`
- `gemini extensions list`
- `gemini extensions update --all`

## Lifecycle Hooks
Hooks allow you to run code at specific points in the geminiCLI lifecycle:
- **`on_session_start`**: Initialize a local database or check for updates.
- **`on_tool_call`**: Intercept a tool call to log it or modify its arguments.
- **`on_message`**: Pre-process the user's prompt or post-process the agent's response.

## Creating an Extension
Use the boilerplate generator to get started:
```bash
gemini extensions new ./my-extension
```
This creates a project with a `manifest.json` and example files.

## Distribution and Safety
Extensions are powerful because they can run arbitrary code on your machine.
- **Always** review the source code of an extension before installing.
- **Avoid** installing extensions from untrusted sources.
- Use the **Policy Engine** to restrict what an extension's bundled tools can do.
