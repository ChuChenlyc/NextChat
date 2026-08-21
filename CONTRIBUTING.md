# Contributing to NextChat

Thank you for your interest in contributing! This document explains how to set up the project locally and what to check before opening a pull request.

> Note: this repository is a fork of [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat). If your change is generally useful, consider proposing it upstream as well.

## Prerequisites

- **Node.js 18** (the `Dockerfile` builds on `node:18-alpine`)
- **Yarn 1.x** (`package.json` declares `packageManager: yarn@1.22.19`)

## Getting started

```bash
# Install dependencies
yarn install

# Start the development server (web)
yarn dev

# Start the desktop (Tauri) development app
yarn app:dev
```

The `dev` script first builds the built-in prompt masks (`yarn mask`) and then starts the Next.js dev server.

## Before opening a pull request

Please run the checks that already exist in this repository:

```bash
# Lint
yarn lint

# Tests (CI mode)
yarn test:ci

# Production build
yarn build
```

The project uses ESLint, Prettier, and husky + lint-staged (see `devDependencies` in `package.json`), so staged files are formatted automatically on commit. Please keep the existing code style.

## Pull request guidelines

- Keep changes focused: one concern per pull request.
- Describe **what** changed and **why**, and link any related issue.
- For UI changes, include a screenshot or short recording when possible.
- Do not commit API keys, access codes, or other secrets. Configuration is done through environment variables (see `README.md` and the `Dockerfile` for the variables the app reads).

## Reporting security issues

Please do **not** open public issues for security vulnerabilities. See `SECURITY.md` for the responsible disclosure process.

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](./LICENSE).
