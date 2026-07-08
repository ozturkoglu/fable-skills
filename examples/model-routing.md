# model-routing — example

A task arrives: "review these 40 log files for anomalies, then tell me what to fix."

**Without routing:** the whole thing runs on the most capable model available — expensive, and most of the 40-file scan is mechanical pattern matching, not judgment.

**With the skill applied:**

```
route: Haiku @ low — scan 40 files for known anomaly patterns (mechanical, fixed criteria)
route: Sonnet @ high — synthesize the scan results into a diagnosis (needs real reasoning)
route: Opus @ high — final call on which fix to ship, since it changes a shared API (high stakes, cross-domain tradeoff)
```

Three tiers, each doing only the part it's suited for. The synthesis and final judgment stay with the model capable of ambiguity resolution; the bulk scan runs on the cheapest tier that can execute a fixed rule.

**Rule 1 in practice ("design up, run down"):** if this 40-file review is going to happen weekly, the first run has the strongest available model design a reusable script or workflow once. Every subsequent week just runs that saved artifact on Sonnet or Haiku — the frontier model isn't paid for again unless the criteria change.
