# Repository Guidelines

## Project Structure & Module Organization

This repository is an early-stage workspace for exploring business agents. Its only tracked project file is currently `README.md`, which records the project idea. There are no source modules, tests, or assets yet.

Keep the root focused on project documentation and configuration. When adding an implementation, group related code into clearly named modules and document the resulting layout in `README.md`. Introduce dedicated test and asset directories when those files are needed.

## Build, Test, and Development Commands

No build system, dependency manifest, or development server is configured. Do not assume commands such as `npm test` or `make build` are available.

Useful repository checks include:

- `git status --short`: inspect pending changes.
- `git diff --check`: detect whitespace errors in tracked changes.
- `git diff`: review edits before committing.

When introducing tooling, document installation, local execution, build, and test commands in `README.md` alongside the required runtime versions.

## Coding Style & Naming Conventions

Use concise Markdown with descriptive headings, fenced code blocks for commands, and relative links to repository files. Keep filenames descriptive and consistent within each directory.

No language-specific indentation rules, formatter, or linter is established. When adding code, choose appropriate conventions and commit the corresponding configuration so contributors can reproduce formatting checks.

## Testing Guidelines

No testing framework or coverage threshold exists yet. New executable functionality should include tests for expected behavior and relevant failure cases. Use descriptive test names and document the test location and invocation when introducing the first framework.

For documentation changes, verify commands and links and run `git diff --check`.

## Commit & Pull Request Guidelines

Existing commit subjects include `Initial commit`, `test`, `123`, and `test3`; they do not establish a consistent convention. Prefer short, imperative subjects describing the change, such as `Document agent setup`.

Keep pull requests focused. Explain the purpose, summarize changes, list validation performed, and link related issues when available. Include screenshots when a change introduces visible interface behavior.
