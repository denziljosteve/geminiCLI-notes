# Level 1: Beginner - 04. File Operations & Workspace Context

## How geminiCLI Sees Your Project
Unlike a standard chat interface, geminiCLI has direct access to your local file system. It uses a set of high-performance tools to understand your workspace.

## Core File Tools

### 1. File Listing (`ls`)
The agent can list directories to understand your project structure. It respects your `.gitignore` by default.

### 2. Searching (`grep`)
If you ask "Where is the API key handled?", the agent uses a regex search (similar to `grep` or `ripgrep`) to find matches across your entire codebase.

### 3. Reading Files
The agent can read specific files. To be efficient, it often reads only the relevant lines rather than the whole file, which saves memory and speeds up response times.

### 4. Writing & Replacing
The agent can create new files or modify existing ones. For modifications, it uses a surgical `replace` tool that identifies exact strings of code and replaces them, ensuring high precision.

## Scoping Your Requests
You can help the agent by being specific about where to look:
- "Look in the `src/hooks` folder and find all React hooks."
- "Create a new file called `tests/test_utils.py`."
- "Ignore the `vendor` directory and find where the database is initialized."

## Safety First
- **Git Integration**: geminiCLI works best in a Git repository. You can always `git checkout .` if you accidentally approve a change you didn't like.
- **Read-Only Mode**: If you want the agent to analyze code without any risk of modification, start it with `--approval-mode plan`.
