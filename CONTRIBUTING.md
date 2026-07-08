# Contributing

## Adding or editing a skill

Each skill lives in `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`) followed by the body. Keep to the existing style:

- **Description is a trigger spec, not a summary.** State exactly when the skill should fire, in enough detail that a model with no other context can decide correctly.
- **Every rule needs a failable check.** If there's no concrete way to tell whether the rule was followed (a command run, a file that must exist, a specific output shown), the rule is unenforceable — rewrite it until there is one.
- **No project-specific leakage.** Skills here must be generic — no company names, personal paths, API keys, or references to a specific codebase. If you're extracting a skill from your own project, strip those before opening a PR.
- **Short.** A skill should be readable in a couple of minutes. If it's growing past that, it's probably two skills.

## Before opening a PR

1. Read your own skill file back and check every claim in the description is actually implemented in the body (and vice versa — no body content the description doesn't mention triggering).
2. Grep your addition for anything that looks like a secret, credential, or personal identifier.
3. If you're adding a new skill (not editing one of the three here), explain in the PR description what failure mode it addresses and why it doesn't fit into an existing skill.

## Scope

This repo is intentionally small. PRs that bundle in a larger framework, a runtime, or dependencies between skills are likely out of scope — open an issue first to discuss before investing the work.
