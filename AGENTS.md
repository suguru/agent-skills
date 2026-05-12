# Repository Guidelines

## Project Structure & Module Organization

This repository stores reusable agent skills. Top-level TypeScript is minimal: `index.ts` is the Bun entry point, `package.json` defines the package, and `tsconfig.json` configures strict TypeScript checking.

Skills live in `skills/<skill-name>/`. Each skill should include:

- `SKILL.md`: primary instructions with `name` and `description` frontmatter.
- `references/`: supporting Markdown loaded only when needed.
- `agents/`: provider-specific metadata such as `openai.yaml`.

Example: `skills/drizzle-orm/SKILL.md` links to focused references under `skills/drizzle-orm/references/`.

## Build, Test, and Development Commands

- `bun install`: install dependencies from `bun.lock`.
- `bun run index.ts`: run the current Bun entry point.
- `bunx tsc --noEmit`: type-check the TypeScript project using `tsconfig.json`.

There are no package scripts yet; prefer adding scripts to `package.json` when commands become part of the normal workflow.

## Coding Style & Naming Conventions

Use ES modules and TypeScript settings already defined in `tsconfig.json` (`strict`, `ESNext`, bundler resolution). Keep JSON, YAML, and Markdown indentation at two spaces where indentation is needed.

Use kebab-case for skill directories, for example `skills/drizzle-orm/`. Keep reference file names descriptive and task-oriented, such as `query-patterns.md` or `migrations-and-config.md`. In `SKILL.md`, use concise imperative instructions and relative links to reference files.

## Testing Guidelines

No automated test framework is configured. For TypeScript changes, run `bunx tsc --noEmit`. For skill changes, manually verify Markdown structure, frontmatter, relative links, and that examples are accurate and actionable. If adding tests later, document the command in `package.json` and keep fixtures near the skill they validate.

## Commit & Pull Request Guidelines

Local git history is unavailable in this checkout, so use concise imperative commit messages: `Add drizzle adapter reference`, `Update skill metadata`. Keep each commit scoped to one skill or infrastructure change.

Pull requests should include a short purpose statement, changed skill paths, validation performed, and any behavior or prompt-surface impact. Link related issues when available. Include screenshots only for UI-facing metadata or rendered documentation changes.

## Agent-Specific Instructions

When editing skills, preserve the progressive-disclosure pattern: keep `SKILL.md` focused, move detailed domain material into `references/`, and link references by relative path. Do not include secrets, live credentials, or environment-specific tokens in examples.
