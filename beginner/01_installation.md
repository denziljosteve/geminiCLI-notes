# Level 1: Beginner - 01. Installation & Environment

## Overview
Installing geminiCLI is the first step toward transforming your terminal into an AI-powered workstation. It is distributed via NPM and requires Node.js.

## System Requirements
- **Node.js**: Version 18.x or higher (LTS recommended).
- **Package Manager**: npm, yarn, or pnpm.
- **Operating System**: Linux, macOS, or Windows (WSL2 recommended for Windows).

## Installation Steps

### 1. Global Installation
Run the following command to install the CLI globally:
```bash
npm install -g @google/gemini-cli
```

### 2. Verification
Check if the installation was successful by querying the version:
```bash
gemini --version
```

### 3. Updates
The CLI is frequently updated with new models and features. To update to the latest version:
```bash
npm install -g @google/gemini-cli@latest
```

## First-Run Configuration
On the first run, geminiCLI may prompt you to:
- Authenticate with your Google account.
- Set a default model (e.g., `gemini-2.0-flash`).
- Choose your preferred language for responses.

## Troubleshooting
- **Permission Errors**: If you encounter `EACCES` errors on Linux/macOS, consider using `nvm` (Node Version Manager) to manage your Node installation without `sudo`.
- **Command Not Found**: Ensure your global npm `bin` directory is in your system's `PATH`.
