# Level 2: Intermediate - 01. Sessions & Resuming Work

## The Philosophy of Sessions
In geminiCLI, a "Session" is a persistent record of a conversation and the associated context. This allows you to stop working at night and pick up exactly where you left off the next morning.

## Managing Sessions from the CLI

### Listing Sessions
To see a history of your past interactions in the current project:
```bash
gemini --list-sessions
```
This output includes the session ID, the date, and a brief summary of the last topic discussed.

### Resuming Work
- **The Shortcut**: `gemini -r latest` (Resumes the most recent session).
- **Specific Resume**: `gemini -r 5` (Resumes session index #5 from the list).

### Deleting Sessions
To clean up old or irrelevant sessions:
```bash
gemini --delete-session 2
```

## Advanced Session Commands (Interactive)

### `/resume`
Inside the REPL, typing `/resume` opens a **Session Browser**. This interactive UI allows you to scroll through past sessions and select one to switch to without leaving the current interface.

### Checkpoints and Branches
You can save specific states of a conversation to return to later:
- `/resume save <name>`: Create a named checkpoint.
- `/resume resume <name>`: Restore a named checkpoint.

## Where are sessions stored?
Sessions are stored locally in your home directory:
`~/.gemini/tmp/<project_hash>/chats/`
They are stored as JSON files, making them portable if you need to manually backup your work.
