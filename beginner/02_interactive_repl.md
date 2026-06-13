# Level 1: Beginner - 02. The Interactive REPL

## Entering the Session
To start geminiCLI in its native environment, navigate to any project folder and simply type:
```bash
gemini
```

## The Interface
The geminiCLI REPL (Read-Eval-Print Loop) is designed for high-velocity coding. It features:
- **Syntax Highlighting**: Code blocks are automatically formatted for readability.
- **Diff Previews**: Before making any file changes, the agent shows exactly what will be added or removed.
- **Tool Progress**: Real-time status indicators while the agent searches, reads, or runs commands.

## Basic Interaction Patterns
### Asking Questions
You can ask about the architecture, logic, or specific files:
- "What does this project do?"
- "Explain the logic in `auth_service.py`."
- "How do I add a new route to the API?"

### Requesting Changes
You can direct the agent to perform tasks:
- "Refactor the `User` class to use data classes."
- "Fix the formatting in all CSS files."
- "Add JSDoc comments to the utility functions."

## The Confirmation Workflow
1. **Instruction**: You give a command.
2. **Thinking**: The agent plans its approach.
3. **Execution**: The agent uses tools (read, search, edit).
4. **Proposed Changes**: If a file needs modification, you'll see a color-coded diff.
5. **Approval**: Press `y` to apply, `n` to reject, or `i` to provide further instructions.
