# ADR-021: Module Communication & Event Contracts

Status: ACCEPTED
Date: 2026-12-17

## Context

Native, Declarative and Developer modules must cooperate without accessing one another's internal storage or requiring simultaneous upgrades. ADR-006/007/009/015–020 govern authorization, audit, instance boundaries, lifecycle, runtime capabilities, versioning, trust and data access.

## Decision

Adopt Hybrid Governed Communication Architecture (Option C). Provide a common Module Communication Layer with a Service Gateway for controlled queries and commands, an Event Bus for asynchronous publish/subscribe, and a Contract Registry describing available operations, events, schemas, compatibility, scope and required capabilities. Contract discovery is permission-filtered and does not authorize invocation. Publish/subscribe does not require the publisher to know its consumers. Use independently versioned public communication contracts following SemVer 2.0.0; include contract compatibility and instance bindings in dependency resolution. Never infer compatibility or silently transform incompatible payloads; any version adapters must be explicitly defined.

Authenticate and route calls and events to authorized module instances. Enforce server-side default deny, explicit denies, applicable user or limited system identity authorization, module capabilities, resource permissions, lifecycle restrictions, and organization/project policies. Require explicit authorization across instance and scope boundaries; membership in the same project alone is insufficient. Separate publication and subscription capabilities, authorize subscriptions at registration and delivery, and authorize subsequent consumer operations independently. Derive and verify sender identity and scope in the platform; do not trust arbitrary module-supplied identity metadata. Actor and correlation metadata convey context, not delegated authority. Background execution uses limited system identities under ADR-017.

Minimize event payloads by default; disclose only contract-required data to authorized recipients. More detailed data may be retrieved through separately authorized service contracts. Carry stable event identity, contract version, source, scope, actor context, occurrence time and correlation/causation information; the exact envelope is open. Protect diagnostic records, queues and recovery operations from unauthorized disclosure. Business events are distinct from the mandatory append-only application audit system (ADR-009); asynchronous operations cannot bypass audit requirements. Never log secrets.

Design reliable delivery for significant business events around at-least-once delivery and idempotent processing, with explicit consistency and recovery guarantees. Do not promise universal exactly-once effects, particularly across external systems. Address the gap between committed business data and event publication, and between application of a side effect and acknowledgment of delivery. Use bounded retries for appropriate transient failures, failure classification, protected diagnostics/dead-letter handling where appropriate, and authorized recovery. Re-evaluate current authorization, lifecycle and compatibility on retry or replay; revocation cannot be bypassed by previously queued events. Prevent uncontrolled recursion, event chains, resource consumption and overload.

## Consequences and open details

This is a logical architecture, not a choice of broker, transport, event sourcing, microservices or deployment topology. Exact contract and envelope schemas, broker/protocol, delivery guarantees per event class, ordering, retention, replay, retry/backoff policies, version adapter mechanics, consistency mechanism (e.g. transactional outbox), cross-module transactions, limits and failure/acknowledgment semantics remain open. Automation Engine and Integration Hub can build on these contracts; their detailed 1.0 scope is not decided by this ADR. Prototype components, names, sample data and timings are illustrative, not implementation specifications.

## Proposed verification cases

- Authorized query to a compatible service contract succeeds; missing command capability or applicable deny prevents execution.
- Publication without subscribers does not depend on consumers being present.
- Unauthorized cross-instance/project subscriptions and spoofed source or scope are rejected; revocation after registration prevents further unauthorized delivery.
- Only authorized, minimized payload data is disclosed; unauthorized contract discovery and diagnostic access are denied.
- Duplicate deliveries do not create unintended duplicate effects; transient failures follow bounded retry policy; incompatible contracts fail safely.
- Recover significant events after a business-data commit and publication failure according to specified guarantees; handle failure after a side effect but before acknowledgment.
- Replay without current authorization is denied; recursive automation chains are bounded; mandatory auditing cannot be bypassed.

These are proposed tests, not executed results.
