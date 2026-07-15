# fable-skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/ozturkoglu/fable-skills?style=flat)](https://github.com/ozturkoglu/fable-skills/stargazers)
[![Made for Claude Code](https://img.shields.io/badge/made%20for-Claude%20Code-d97757)](https://docs.claude.com/en/docs/claude-code)

Four small, independent [Claude Code](https://docs.claude.com/en/docs/claude-code) skills that keep long agentic coding sessions honest and cheap: don't flag a problem you haven't confirmed, don't burn a frontier model on work a cheap one can do, don't let your own setup rot, and don't trust a single unverified pass on a finding that matters. Each is a plain-language `SKILL.md` you can read in two minutes and drop in today.

No shared runtime, no dependencies between them, nothing to install beyond copying a folder. Use one, two, or all four.

## What's included

| Skill | Purpose |
|---|---|
| [`execution-guardrails`](skills/execution-guardrails/SKILL.md) | Always-on rules: never flag a problem you haven't directly confirmed, batch minor warnings instead of dribbling them out, and use word-boundary-safe find-and-replace with a post-pass corruption check. |
| [`model-routing`](skills/model-routing/SKILL.md) | A tier ladder (Haiku → Sonnet → Opus → frontier) with a core rule: design once on the strongest available model, save the artifact, then execute it on a cheaper tier every time after. |
| [`setup-audit`](skills/setup-audit/SKILL.md) | A five-stage method for auditing your own Claude Code setup (CLAUDE.md files, skills, settings, memory) — inventory with evidence, verify findings, fix what's safe, explain in plain language, and distill anything reusable into a new skill. |
| [`verification-chain`](skills/verification-chain/SKILL.md) | A five-step pipeline for turning a research finding into something you can trust: self-research, a free second opinion, self-verification of that opinion, exactly one top-tier audit pass, then a report — with a validated fallback tier for when the top tier isn't available. |

## Install

Copy the skill directory you want into your skills folder:

```bash
cp -r skills/execution-guardrails ~/.claude/skills/
cp -r skills/model-routing ~/.claude/skills/
cp -r skills/setup-audit ~/.claude/skills/
cp -r skills/verification-chain ~/.claude/skills/
```

For a single project instead of globally, copy into that project's `.claude/skills/` directory.

## Why these four

Each one comes from a failure mode that kept recurring across long, multi-session agentic work:

- **Claims reported as fact with no check behind them.** `execution-guardrails` makes every flag name the command, file, or line that proves it.
- **Expensive models spent on cheap work.** `model-routing` puts judgment on the frontier tier and execution on the cheap tier, and keeps you working when the frontier model is rate-limited or gone.
- **A setup that quietly drifts out of date because nothing audits it.** `setup-audit` is the periodic sweep that catches stale paths, broken references, and contradictory rules.
- **A single pass — even a good one — missing something a second, independent pass would catch.** `verification-chain` adds a free second opinion and exactly one top-tier audit, instead of either trusting one pass or paying for many expensive ones.

Each skill carries a "failable check" — a concrete way to tell whether it was actually followed, not just gestured at.

These three are extracted from a larger personal staged-execution discipline (nicknamed "fable-mode" during development). That broader system isn't included here — its license status wasn't clear enough to redistribute — so what's published is only the self-contained part. These skills stand on their own and don't depend on it.

## Usage notes

- `execution-guardrails` is meant to be always-on — no trigger phrase needed, it should just hold on every task.
- `model-routing` is most useful at the start of any substantial or multi-step task, or whenever you're about to spend a scarce frontier-tier model on something a cheaper tier could execute.
- `setup-audit` is a periodic or on-demand check — run it when your setup feels stale, before switching to a different model tier long-term, or after noticing repeated process failures.
- `verification-chain` triggers on an explicit ask for verification, audit, or a reliable conclusion on a multi-step analysis — not on simple lookups or single-file edits. Run its setup step once per new environment so it knows what second-opinion tool and fallback tier you actually have.

## Examples

See [examples/](examples/) for a worked before/after for each skill.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
