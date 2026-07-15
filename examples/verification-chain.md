# verification-chain — example

A user asks: "Verify this finding before I act on it — a metric on our
data looks off in a way that could mean a real problem, or could just be
noise."

**Without the chain:** one model reads the data once, writes up an
opinion, and it goes straight into the report. If that one pass missed a
confound or a data-quality issue, nobody catches it until it's already
been acted on.

**With the skill applied:**

```
1. Research directly (session model): pull the numbers, compute the
   split, write up the raw finding.
2. Second opinion (free tool): "try to refute this" — comes back with
   three concerns, one of which turns out to be a real data error.
3. Self-verify: re-open the source data, confirm the data error,
   confirm the other two concerns are weaker than claimed. Corrected
   write-up produced.
4. One top-tier audit pass: given the corrected write-up, independently
   re-derives one of the numbers itself, catches a smaller mistake the
   first two steps missed, delivers the final verdict.
5. Report: session model writes the final report, naming which tool did
   step 2, what step 3 confirmed, and which tier did step 4.
```

Three independent looks at the same finding (steps 1, 2, 4), each at a
different cost tier, each catching something the others didn't — for
roughly the cost of a single top-tier pass plus a free second opinion,
not three full top-tier passes.

**Tier-fallback in practice:** if the top tier is unavailable for step 4,
the fallback tier runs the same audit. In one tracked case this produced
the same verdict, with the same reasoning structure, at a meaningfully
lower token cost than the top-tier run it replaced — evidence the
fallback is usable, not just a hopeful guess.
