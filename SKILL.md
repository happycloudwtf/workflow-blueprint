---
name: workflow-blueprint
description: Universal AI skill for designing, implementing, reviewing, and evolving durable business workflows, state machines, sagas, approvals, retries, timers, compensation, and orchestration. Use automatically when a task has multi-step business progress, waits for people or external systems, partial failure, retries, resumability, or state transitions—even when it is described as a job, process, onboarding flow, checkout, import, approval, or background task. Keep business workflow state distinct from transport events and choose the smallest durable mechanism that fits.
---

# Workflow Blueprint

Design the business process before choosing its runner. A workflow is the durable, observable business state and its allowed transitions; a job is an execution attempt; an event is a message crossing a boundary. Do not use a broker event name as the source of truth for current business state.

## Scope and guardrails

Use this blueprint for workflows that can pause, resume, retry, compensate, or outlive a request. It applies to synchronous flows too when they have meaningful states or failure recovery. Do not introduce a workflow engine, event store, queue, or distributed transaction merely because the diagram looks sophisticated. First inspect the existing database, worker, scheduler, API, transaction, and test conventions.

Before editing, trace a representative instance from entry through its writes, effects, and recovery. Identify the owning aggregate/process, authoritative storage, command entry points, side effects, existing consumers, deployment model, and compatibility constraints. For design or audit, report the contract and risks without editing or scaffolding infrastructure.

## Model the workflow

Write a small state table before code:

| From | Input / actor | Guard | To | Atomic writes / follow-up intent |
|---|---|---|---|---|
| `awaiting_approval` | `Approve` / authorized reviewer | Before deadline, current revision | `approved` | Record decision; enqueue notification if required |
| `awaiting_approval` | `ApprovalDue` / scheduler | At or after deadline, current approval round | `expired` | Record expiry; no approval effect |

Define:

- a stable workflow ID and business correlation ID;
- lifecycle states (`pending`, active states, `completed`, `failed`, `cancelled`, or domain-specific equivalents);
- terminal states and whether restart/reopen is legal;
- commands (intent to change state), internal signals, and external events;
- guards and invariants, including authorization and version/concurrency checks;
- deadlines, timers, retry policy, maximum attempts, and manual intervention path;
- compensation as an explicit business action—not an assumed database rollback;
- an audit/history policy sufficient to explain who/what/when/why;
- data retention, redaction, and recovery behavior.

Check guards against authoritative state at the write boundary, with compare-and-set, a lock, or equivalent. Define who wins races such as approve vs. expire, including the clock and what happens at the deadline; a late sweep must not implicitly extend the deadline. Reject stale or illegal input without effects. For a retried command, return the recorded outcome for the same authorized intent and scoped idempotency key; reject key reuse with a different payload. Persist deadlines and wake-up identity when restart must preserve them; bind timers and callbacks to the current step/round so late arrivals cannot advance a reopened workflow.

### Business state versus transport events

**Business state** answers “what is true now?” and is authoritative at the workflow or domain owner. **Execution state** tracks attempts, leases, and retries; a failed attempt is not automatically a failed workflow. **Transport state** tracks what was published or acknowledged; it may lag or be replayed and is not the source of truth. Event sourcing is a separate architecture with an explicitly authoritative event store, not a property of a broker or outbox.

`ApproveOrder` requests a decision; `OrderApproved` reports the committed fact; delivery acknowledgement only describes message handling. Map incoming events to guarded signals rather than directly setting status from the payload. Maintain a distinct business audit trail where needed. For message identity, schemas, delivery, and replay, see [Event Architecture Blueprint](https://github.com/happycloudwtf/event-architecture-blueprint).

## Choose an execution shape

- **Single transaction + request/response:** use for short, bounded work with no waits or external side effects.
- **Persisted state + existing worker/scheduler:** use for retries, timers, and resumability without adding infrastructure.
- **Orchestrated workflow:** use when one coordinator owns sequence, timeout, and compensation decisions.
- **Choreographed process:** use only when participants can tolerate weaker global visibility and independently handle duplicates/out-of-order messages.
- **Saga:** use when multiple local transactions need compensating actions; document compensation limits and the user-visible intermediate states.
- **Workflow engine:** consider only when durable timers, replay, execution history, fan-out, or operator controls exceed what the existing stack can safely provide.

SCXML is a useful semantic analogue for explicit states, guarded transitions, compound/parallel states, and entry/exit actions; borrow the model, not necessarily XML or an engine. Temporal is an analogue for durable execution, retry-safe activities, and version-aware rollout; its guidance that activities may run more than once means external writes need idempotency keys. Adapt both to the repository's existing persistence and workers.

## Side effects and failure

Keep transition/state persistence separate from effect execution, but make the intended relationship explicit:

1. Validate command and current version.
2. In one local transaction, apply the business transition, record an outbox item (if an integration event is required), and record an effect/task intent when appropriate.
3. A relay/worker performs the effect with a stable idempotency key.
4. Record success/failure and retry or compensate through another guarded transition.

The transactional outbox avoids the dual-write gap without 2PC: a committed state change has a durable message to relay, while rollback has none. It does not guarantee exactly-once delivery. Relays can publish twice, so consumers and effect handlers must be idempotent. Preserve per-aggregate ordering where the business requires it; do not claim global ordering.

Classify errors:

- Validation/authorization failure: reject without changing state; a legitimate business denial may itself be a modeled outcome.
- Transient dependency failure: bounded retry with backoff and jitter, within the workflow deadline.
- Timeout: represent unknown outcome separately from confirmed failure; query status with the operation reference before compensating or resending. Leases coordinate workers but cannot make remote effects idempotent.
- Exhausted/permanent failure: identify the business consequence, authorized operator, and safe resume/reconcile actions. A dead-letter record alone is not a business outcome.
- Cancellation: distinguish request from completion; define how to handle in-flight work and late success. Compensate only known or reconciled effects with explicit idempotent steps, dependencies, and a visible path for failed or impossible compensation.

Use a stable provider key per logical effect across attempts and restarts. Confirm its scope and retention. If a provider offers neither idempotency nor reliable lookup, stop and surface uncertainty instead of blindly resending an irreversible operation.

## Compatibility and evolution

Track state schema, process definition, and public message contract separately. Decide whether active instances finish on their definition version, get a controlled migration, or can safely resume on the new definition. Account for queued timers, callbacks, pending effects, API/UI status readers, and old workers that could write unsupported state; deploy compatible readers or fence old writers before activation. A state addition is breaking if old readers cannot handle it. If using a replay-based engine, test recorded histories against changed code or pin/drain. Document rollback after new state has already been written, the removal gate for old code, and any migration requiring approval.

Public events evolve independently. Verify old queued/replay payloads still map to valid signals and a rolled-back consumer cannot silently reinterpret a new format.

## Verification without new infrastructure

Use the repository's existing test runner and storage. Verify applicable cases:

- each modeled transition and representative illegal inputs (including wrong actor and wrong state);
- terminal-state behavior and duplicate command handling;
- optimistic-concurrency conflict;
- retry after worker crash at each side-effect boundary;
- timeout with unknown external outcome;
- duplicate, delayed, and out-of-order event delivery;
- outbox rollback/commit behavior and relay replay;
- compensation failure and manual recovery;
- old state/event payloads after deployment;
- redaction and authorization on status/history queries.

Use the [manual scenarios](references/manual-scenarios.md) for approval races, ambiguous completion, and active-version rollout. Assert persisted state, audit history, effect counts, and emitted facts—not only return values. Verify that restarting resumes from durable state, not process memory. Report what was tested versus simulated or unverified.

## Sources and adaptations

- [W3C SCXML Recommendation](https://www.w3.org/TR/scxml/) — explicit event-driven state machines, guards, compound/parallel states, entry/exit semantics. Adapted as a state/transition vocabulary; no SCXML runtime is required.
- [Temporal Activity Definition: Idempotency](https://docs.temporal.io/activity-definition#idempotency) — activities can execute more than once; use stable idempotency keys and granular retryable work. Adapted to ordinary workers and APIs.
- [Temporal Worker Versioning](https://docs.temporal.io/worker-versioning) — pinned versus auto-upgrade execution. Adapted as pin/drain/version-gate guidance for long-lived workflows.
- [Microservices.io: Saga](https://microservices.io/patterns/data/saga.html) — local transactions coordinated with compensating transactions and explicit client outcome handling. Adapted without requiring microservices.
- [Microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — atomically persist domain change and message intent, then relay; duplicates remain possible. Adapted to existing database + worker arrangements.
- [CloudEvents v1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md) — interoperable event context and schema/version metadata. Use the envelope only when it fits the transport.
- [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) — message channels, operations, schemas, and correlation metadata. Use as documentation/contract guidance, not mandatory tooling.
- [Blueprint collection](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md) — companion blueprint map; use alongside codebase, data-model, API, integration, and observability blueprints where present.

## Output contract

When asked to design or review a workflow, return: (1) scope and owner, (2) state/transition table, (3) commands/events distinction, (4) persistence and execution shape, (5) failure/retry/compensation policy, (6) compatibility plan, (7) verification scenarios, and (8) explicit assumptions and guarantees. When implementing, keep the same decisions visible in code, tests, and documentation.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

