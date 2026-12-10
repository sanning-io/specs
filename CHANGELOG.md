# Changelog

## 1.1 (proposed, waits for ratification)

A minor version: it adds, and a 1.0 record reads as before.

- `run.approval_event_id` on `agent.tool_call.started`: the `event_id` of the approval answer that let the call run. Sanning receives it in `private`, as every id.
- `gen_ai.tool.name` and `approval.arguments_hash` on `agent.approval.requested` and `agent.approval.resolved`: the action an answer allows. On an answer that approved or edited, the tool name is required, in clear or hidden; the arguments hash is in the `full` row.
- The content of a 1.1 `agent.tool_call.started` is the arguments as executed, so its content hash equals the answer's arguments hash when the call ran as allowed.
- Step 7k: the findings `ran_other_than_approved` and `ran_more_than_once`, and `ran_after_refusal` read through the link. No finding moves a verdict.
- A linked start names the tool, in clear or hidden. A missing name reads `missing_field` at step 5.
- The two halves of an approval do not compare `gen_ai.tool.name`.
- `gen_ai.data_source.id` on `agent.retrieval.started` and `agent.retrieval.ended`: the data source a retrieval reads, OpenTelemetry 1.41.0's name for it. Optional, a text, hidable, in the `standard` row. The two halves of a retrieval compare it where both commit a value, a hidden id by its hash, and a mismatch reads `pair_field_mismatch`.
- An answer written in a later invocation can omit `approval.policy_hash`.
- One schema directory per version: [`schemas/sanning.agent/1/`](schemas/sanning.agent/1/), unchanged, and [`schemas/sanning.agent/1.1/`](schemas/sanning.agent/1.1/). 795 cases. `event-schema/unknown-minor` and `event-schema/unknown-minor-new-type` now name `sanning.agent/1.2`, because 1.1 is known.

## 1.0 (ratified 2026-10-30, published 2026-11-07)

The first release:

- `sanning.agent/1` version 1.0: the vocabulary in [`specs/agent-events.md`](specs/agent-events.md), one JSON Schema per type in [`schemas/sanning.agent/1/`](schemas/sanning.agent/1/), and 635 cases in [`conformance/cases/`](conformance/cases/), read by the reference reading in [`scripts/read.mjs`](scripts/read.mjs).
- The `sanning.events/v2` profile that carries the vocabulary, in [`specs/events.md`](specs/events.md).
