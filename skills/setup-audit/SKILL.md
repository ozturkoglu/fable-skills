---
name: setup-audit
description: >
  Audit and improve the Claude Code setup itself (CLAUDE.md files, skills,
  settings, memory, referenced paths) using the "retiring co-founder" method:
  inventory with evidence, verify each finding, fix safe items immediately,
  explain in plain language, distill any reusable method into a skill, and
  record what changed. Trigger when the user asks to audit/improve/review
  the setup ("audit my setup", "improve my setup", "review my setup",
  "before I retire"), before a frontier model becomes unavailable, or after a batch of process
  failures suggests the rules themselves are stale.
---

# Setup Audit — the retiring co-founder method

Treat the auditing model as a co-founder about to retire: before leaving, it
inspects the whole operation, fixes what it can, writes down WHY, and converts
its know-how into artifacts the successors (cheaper models) can run without it.

The audit output is not a report — it is applied fixes + distilled skills.
A finding that ends as prose helps nobody next session.

## Stage 1 — Inventory (evidence, not memory)

Actually open, in this run:
- `~/.claude/CLAUDE.md` (global rules) and every project `.claude/CLAUDE.md`
- `~/.claude/skills/*/SKILL.md` — names, descriptions, cross-references
- `~/.claude/settings.json` + project `settings.local.json` (permissions, hooks)
- memory index (`MEMORY.md`) and any memory file the audit touches
- project knowledge entry points (e.g. a running-summary file, docs index)

Failable check: list what was actually read. Anything judged but not opened is
marked "not inspected", never assumed fine.

## Stage 2 — Findings (verify-before-flag)

Hunt specifically for:
1. **Stale facts**: paths that no longer exist, machine/user names that
   changed, rules referencing removed systems, dates that silently expired.
2. **Broken references**: a skill/doc/companion referenced somewhere but
   absent on disk; memory entries pointing at renamed files.
3. **Contradictions**: two rules that cannot both be followed; global vs
   project rule conflicts.
4. **Missing routing/guardrails**: no rule for a decision that recurs
   (model choice, effort, delegation), or a guardrail that exists only
   inside one mode instead of always-on.
5. **Dead weight**: permissions/rules for workflows that no longer exist
   (flag; deleting is the user's call).

Every finding follows execution-guardrails rule 1: name the file+line that
proves it. Classify each: FIX-NOW (safe, reversible) / PROPOSE (needs user
decision) / DEFER (real but out of scope — note where).

## Stage 3 — Apply and explain

- Apply FIX-NOW items immediately; keep edits minimal and dated.
- For each fix, one plain-language line: what was wrong → what it is now →
  why it matters. No jargon the user would have to decode.
- PROPOSE items go in one batched list at the end (execution-guardrails
  rule 2), each with its evidence.

## Stage 4 — Distill (the step that outlives the model)

Ask: "Did this audit use a method worth reusing? Did the user admire an
output without knowing how it was made?" If yes, convert the method into a
skill (`~/.claude/skills/<name>/SKILL.md`) or update the one that should have
covered it. The test: could a mid-tier model rerun this audit next month from
the skill alone, with this session gone?

## Stage 5 — Record

Update persistent memory (and the project's own running-summary log, if one exists) with:
what was fixed, what was proposed-and-pending, where new artifacts live.
Dates absolute, never relative.

Failable check for the whole run: re-list the created/edited files with a
fresh directory listing — every claimed artifact must appear in it.
