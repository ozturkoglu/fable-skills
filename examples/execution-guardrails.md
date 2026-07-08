# execution-guardrails — example

**Without the skill:**

> "I checked the auth module and didn't find any rate limiting — this looks like a security gap."

No file or command is named. Maybe rate limiting exists in a middleware file that wasn't checked.

**With the skill:**

> "Grepped `src/**/*.ts` for `rateLimit|throttle` — no matches. Checked `src/middleware/` (3 files, all read) — no rate-limiting middleware registered. Confirmed gap: `src/routes/auth.ts:42` has no rate limit on `POST /login`."

The claim now names the exact search performed and the exact line that demonstrates the gap — satisfying the skill's failable check (rule 1).

**Warning batching in practice:**

Instead of interrupting with each minor nit as it's found ("this variable could be renamed", "this import is unused", "this comment is stale"), the model collects them and presents all three together once the threshold is hit, each tagged confirmed or suspected — unless one of them touches credentials or data loss, in which case it surfaces immediately regardless of the batch.
