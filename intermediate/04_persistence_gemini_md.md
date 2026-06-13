# Level 2: Intermediate - 04. Persistence with GEMINI.md

## The Role of GEMINI.md
`GEMINI.md` is a special file you place in your project root. It acts as a "System Prompt Extension" specifically for your project. Every time geminiCLI starts, it reads this file to understand the "rules of the house."

## Why use it?
Without a `GEMINI.md`, the agent has to guess your preferences or wait for you to tell them in every session. With it, the agent "just knows."

## Recommended Content

### 1. Coding Standards
Tell the agent which libraries, patterns, or styles you prefer:
- "Always use TypeScript for new files."
- "Prefer Arrow Functions over the `function` keyword."
- "Use Tailwind CSS for all styling."

### 2. Architecture Overview
Explain the "big picture" that might not be obvious from the file structure:
- "The `core/` directory contains business logic and should never import from `ui/`."
- "We use a Repository Pattern for database access."

### 3. Testing Requirements
- "Every bug fix must include a corresponding test case in `tests/`."
- "Use `vitest` for unit tests and `playwright` for E2E."

### 4. Workflow Guidance
- "Before refactoring, always search for existing usages of the component."
- "Summarize your changes in the terminal before asking for approval."

## Example GEMINI.md
```markdown
# Project Rules
- Language: Python 3.11+
- Framework: FastAPI
- Styling: PEP 8
- Special Note: The `legacy/` folder is read-only. Do not attempt to fix bugs there.
```
