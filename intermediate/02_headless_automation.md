# Level 2: Intermediate - 02. Headless Mode & Automation

## What is Headless Mode?
Headless mode (non-interactive) allows you to run geminiCLI as a single command. The agent executes your prompt and exits immediately upon completion. This is the cornerstone of AI-driven automation.

## Usage Patterns

### The `--prompt` Flag
The basic syntax is:
```bash
gemini --prompt "Write a README.md for this project based on the source code."
```

### Piping Data
You can pipe the output of other commands into geminiCLI:
```bash
cat error.log | gemini -p "Explain this error and suggest a fix."
```

### Output Formats
For integration with other scripts, you can specify the output format:
- `--output-format text` (Default)
- `--output-format json` (Structured JSON output)
- `--output-format stream-json` (Useful for real-time processing)

## Use Cases for Automation

### 1. Pre-commit Hooks
You can use geminiCLI to automatically check for security vulnerabilities or style issues before every commit.

### 2. CI/CD Pipelines
In your GitHub Actions or GitLab CI, you can have geminiCLI:
- Generate documentation for every PR.
- Summarize changes for a changelog.
- Perform an initial "AI Code Review."

### 3. Batch Refactoring
Use a bash script to loop through multiple microservices and apply a standard change:
```bash
for dir in services/*; do
  cd $dir && gemini -p "Update the logging library to version 2.0" && cd ../..
done
```

## Exit Codes
When running headlessly, pay attention to exit codes:
- `0`: Success.
- `53`: Turn limit exceeded (the task was too complex for a single prompt).
- Other non-zero: Error during execution.
