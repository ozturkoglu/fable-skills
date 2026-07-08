---
name: model-routing
description: >
  Route work across model tiers (frontier / Opus / Sonnet / Haiku / external
  engines) and effort levels by task difficulty and cost. Trigger proactively
  at the start of any substantial task, when designing a workflow or spawning
  subagents, when the user asks which model to use ("which model", "route",
  "cost"), or whenever the scarcest/most capable tier is about to be spent
  on something a cheaper tier could execute.
---

# Model Routing

Purpose: get frontier-quality results at workhorse cost, and stay functional
when the scarcest/most capable tier is rate-limited, withdrawn, or
quota-exhausted.
Expensive tokens buy **judgment**; cheap tokens buy **execution**.

## The ladder

| Tier | Use for | Never for |
|---|---|---|
| **Haiku** | bulk mechanical work: file shuffling, extraction, format conversion, mass scans with fixed criteria | anything needing synthesis or ambiguity resolution |
| **Sonnet** | DEFAULT workhorse: exploration, codebase scanning, standard coding, stats scripts, report drafting, running pre-designed workflows | final verdicts on strategy/architecture when a higher tier is available and the stakes are high |
| **Opus** | hard debugging, cross-domain synthesis, high-stakes review — the frontier tier for most day-to-day use | bulk exploration (waste), tasks Sonnet handles cleanly |
| **Frontier** (scarcest tier — whatever your newest, most capable, quota-limited model currently is) | one-shot judgment calls: architecture/strategy verdicts, meta-label arbitration, audits, and DESIGNING reusable artifacts (workflows, skills, prompts, routing rules) | execution of anything already designed; exploration; scanning; repetitive runs |
| **External engines** (e.g. a different vendor's model, a local model) | independent second opinions, web-grounded cross-checks, jobs where latency doesn't matter | anything touching credentials or other irreversible external actions |

If unsure which tier a task needs, start one tier lower and escalate on a
concrete failure — not on vibes. Escalation ladder: Haiku → Sonnet → Opus →
frontier → user.

## Rule 1 — Design up, run down (the core rule)

When a task will recur or fan out, do NOT run it on the frontier tier. Instead:

1. Have the strongest available model design the artifact ONCE: a dynamic
   workflow, a skill, a prompt template, a script.
2. Save the artifact to disk (workflow file, `~/.claude/skills/`, project
   `scripts/`).
3. Execute it on Sonnet (or Haiku for mechanical stages) every time after.

A well-designed workflow produces near-identical results on Sonnet, Opus, or
the frontier tier — the intelligence is in the design, so paying frontier
prices for the execution is pure waste.

Failable check: after any frontier-tier design session, name the file path
where the reusable artifact was saved. No saved artifact = the design work
evaporates with the session and the spend was wasted.

## Rule 2 — Subagent tier routing

When spawning subagents (Agent tool `model` param, workflow `agent()` calls):
the orchestrator keeps synthesis and final judgment; workers route down-tier.
Sonnet for stages needing real reasoning, Haiku for mechanical stages, the
orchestrating model itself ONLY for what no cheaper tier can verifiably do.

## Rule 3 — Effort dial

Effort is a per-task setting, not a set-and-forget one.

- **low / medium**: routine edits, lookups, short scripts.
- **high / xhigh**: hard problems — the marginal-value sweet spot.
- **max / ultracode**: reserved for the very hardest problems (gnarly
  concurrency, deep architectural knots). CAUTION: these can overthink,
  overextend, and produce WORSE results on ordinary tasks. Do not leave them
  on across a whole session.

Watch the model work; when it returns, re-evaluate: too shallow → raise
effort, churning/overbuilding → lower it. A frontier model on low effort often
beats a mid model on max effort at similar cost — compare before defaulting up.

## Rule 4 — Scarce-quota guard

Before sending ANY task to the scarcest tier, answer in one line: "Does this
need frontier judgment, or just execution?" If execution → downshift and, if
the task recurs, apply Rule 1. Batch pending frontier-level questions and
spend the quota in consolidated sessions, not drip-fed one-offs.

## Session bookkeeping

At the start of substantial work, state the routing in one line:
`route: <tier> @ <effort> — <one-clause reason>`. This costs nothing and makes
misroutes visible immediately.
