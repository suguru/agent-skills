# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Architecture

This repo is a collection of **agent skills** — reusable definitions that instruct AI agents how to handle domain-specific tasks correctly.

Each skill lives under `skills/<skill-name>/` and contains:

- **`SKILL.md`** — the primary skill definition with frontmatter (`name`, `description`) and step-by-step instructions the agent follows when invoked.
- **`references/`** — supporting markdown files linked from `SKILL.md` for domain-specific details (e.g., query patterns, schema conventions). These are read on-demand for the relevant subtask rather than loaded upfront.
- **`agents/`** — YAML definitions for specific AI providers (e.g., `openai.yaml`), describing how to surface the skill in that platform's interface.

### Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md` with frontmatter `name` and `description` fields
2. Add reference files under `skills/<skill-name>/references/` for content too long to include in `SKILL.md`
3. Add `skills/<skill-name>/agents/<provider>.yaml` for provider-specific interface metadata
