# Level 3: Advanced - 01. Skills and Expertise

## What are Agent Skills?
Skills are modular packages of "expertise" that can be dynamically loaded into a geminiCLI session. They provide the agent with specialized instructions, tools, and background knowledge for specific domains.

## How Skills are Triggered
Skills use a **Semantic Trigger** system. Each skill has a description (e.g., "Expertise in refactoring React components to use Hooks"). When your prompt relates to that topic, the agent automatically "activates" the skill.

## Skill Tiers
1. **Built-in Skills**: Shipped with geminiCLI (e.g., core coding skills).
2. **User Skills**: Your personal skills stored in `~/.gemini/skills/`.
3. **Workspace Skills**: Skills specific to a project, stored in `.gemini/skills/`.
4. **Extension Skills**: Skills provided by third-party extensions.

## Managing Skills

### From the Terminal
- `gemini skills list`: See all discovered skills.
- `gemini skills install <url/path>`: Add a new skill.
- `gemini skills enable/disable <name>`: Toggle specific skills.

### Inside the REPL
- `/skills list`: Check which skills are active in the current conversation.
- `/skills reload`: Refresh the skill registry if you've added new files.

## Why use Skills?
Instead of having a massive 20,000-line system prompt that knows "everything" (which would be slow and expensive), geminiCLI stays lean and only loads the "Expertise" it needs for the task at hand. This makes the agent more accurate and faster.
