# setup-audit — example

Running the skill against a Claude Code setup that's grown organically over several months might surface findings like:

```
Stage 1 — Inventory
Read: ~/.claude/CLAUDE.md, ~/.claude/skills/*/SKILL.md (6 files),
~/.claude/settings.json, project .claude/CLAUDE.md, MEMORY.md.
Not inspected: settings.local.json (not present in this project).

Stage 2 — Findings
1. [FIX-NOW] ~/.claude/CLAUDE.md:14 references a "deploy-check" skill
   that no longer exists on disk (checked ~/.claude/skills/ — absent).
2. [PROPOSE] Two skills both claim to own "which model should I use"
   decisions with conflicting tier ladders — needs a user call on which
   wins.
3. [DEFER] settings.json grants broad shell permissions unrelated to
   this audit's scope — flagged, not touched.

Stage 3 — Apply and explain
Fixed #1: removed the dead reference from CLAUDE.md:14. It pointed at
a skill deleted three months ago; kept it from erroring on load, but
was otherwise inert.

Stage 4 — Distill
This audit's "check every SKILL.md cross-reference against what's
actually on disk" step is reusable — folded into setup-audit itself
rather than spun out separately.

Stage 5 — Record
Updated MEMORY.md with the dead-reference fix and the pending
proposal from finding #2.
```

Every finding names the file and line that proves it (per `execution-guardrails` rule 1) — nothing is flagged from memory or assumption.
