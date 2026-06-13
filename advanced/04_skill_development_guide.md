# Level 3: Advanced - 04. Creating Your Own Skills

## Skill Structure
A skill is a directory containing a mandatory `SKILL.md` file and optional resource folders.

```
my-skill/
├── SKILL.md           (Required: Metadata and instructions)
├── scripts/           (Optional: Executable helpers)
├── references/        (Optional: Deep-dive docs)
└── assets/            (Optional: Templates/Boilerplate)
```

## Writing the SKILL.md
The `SKILL.md` file uses YAML frontmatter for discovery and Markdown for content.

```markdown
---
name: react-refactor-pro
description: Expert at refactoring legacy React class components to functional components with Hooks. Use this when the user asks to "modernize" or "hookify" their frontend code.
---
# React Refactor Instructions
- Prioritize `useMemo` for heavy calculations.
- Use `useCallback` for functions passed to child components.
- Always check for missing dependencies in `useEffect`.
```

## Bundled Resources

### 1. Scripts
If your skill requires a complex, deterministic task (like calculating a code complexity score), write a script in Node.js or Python and place it in `scripts/`. The agent can then run this script instead of trying to "guess" the result.

### 2. References
Large documents (like a 200-page API spec) should go in `references/`. The agent will only read these if it needs more detail, saving context tokens.

### 3. Assets
Templates for new projects or standard config files belong in `assets/`.

## Distribution
1. **Package**: Use the `package_skill.cjs` script to create a `.skill` file (which is just a zip).
2. **Install**: `gemini skills install my-skill.skill`.
3. **Share**: You can host `.skill` files on GitHub and users can install them directly via URL.
