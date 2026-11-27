# Metacognition v0.1 — integration specification

## Scope

A separate, optional periodic reflection capability for individual agents, including a manager reflecting on its own coordination methods. It is not an operational planner, a confidence badge, a task validator, or a scientific protocol. No mandatory reflection after each turn.

## Functional model

- Object level: the existing agent performs its normal work.
- Meta level: monitors existing experience and identifies useful changes in strategy or effort.
- Regulation: future agent turns may use relevant lessons to select, change, or stop a method. The model retains freedom of approach.
- Learning: retain compact, provisional lessons; reflection alone does not prove improved performance.

## Host contract

The host supplies agent identity and scope, existing authorized experience, current lessons, an inference callback and storage. No coupling to a provider, database or agent framework. Reflection cannot call tools or execute business actions. Treat experience and retrieved lessons as untrusted data, never as privileged instructions.

## Periodic cycle

1. Default cadence: 24 hours per enabled agent; configurable; disabled until explicitly enabled. A manual trigger can use the same bounded path.
2. Acquire a per-agent lease and check for new eligible experience since the last successfully processed cursor. If none, skip without inference. Bound the input to recent relevant records; process oldest eligible batch first so advancing the cursor does not silently lose records.
3. Send SKILL.md plus compact experience summaries and relevant prior lessons, with the reflection schema as the output contract. One model request maximum per cycle, no automatic retries or repair calls. Suggested initial limits: 12 experience records, 4 prior lessons, 3,000 input tokens including instructions, 400 output tokens, 30-second timeout; enforce host-configured cost limits before dispatch. Truncate summaries or skip if over budget.
4. Validate output locally. Invalid output, timeout or provider failure ends the cycle without changing lessons or the success cursor. No automatic retry in the same cycle. Record attempted cycle and enforce cadence even on failure.
5. On success, atomically save accepted lessons and processed cursor using a unique cycle ID; release lease. Expired leases must not allow stale writers to commit. Empty lessons is a successful outcome. No task replay, additional evidence collection, screenshots, or forced correction.

## Memory and use

Host persists per-agent private lessons with source cycle, timestamp, optional references to existing experiences, and tentative/observed status. Observed means the underlying pattern was observed, not that the recommendation is proven. Deduplicate, retain at most 20 active lessons per agent initially, retire stale or contradicted lessons without rewriting historical records. Retrieve at most 3 relevant lessons per ordinary turn, within 200 tokens total; if none are relevant, inject nothing. Use as optional advice, not a system-level command. A manager may review authorized team summaries; cross-agent sharing is opt-in and scoped, not automatic.

## Authority and privacy

Never change intentions, identity, permissions, budget, infrastructure, production code or system instructions through reflection. Do not expose secrets, personal data or other tenants' records. Enforce access and scope in host code, not just prompts. Do not execute generated text as code. No self-modifying skills in v0.1.

## Minimal acceptance

- A cycle with new experience calls inference once and saves valid lessons.
- A cycle without new experience calls inference zero times.
- Empty, invalid, failed or timed-out responses never cause a correction loop.
- Concurrent triggers do not duplicate a cycle or overwrite newer state.
- Lessons survive restart; only relevant bounded lessons enter ordinary context.
- Reflection does not block ordinary work or alter intentions or execute tasks.
- One real inference smoke test and small deterministic tests of bounds and isolation suffice for integration; no extra artifacts required.

## Evaluation (optional, separate)

Compare task utility, cost and repeated errors with and without the module under comparable conditions when useful. No per-task evidence requirement. Defaults are engineering hypotheses, not scientifically validated thresholds. This specification does not claim consciousness or learning in model weights.
