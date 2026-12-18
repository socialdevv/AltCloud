# ADR-024: Module Observability, Diagnostics & Operational Health

Status: ACCEPTED
Date: 2026-12-18

## Context

A self-hosted installation can serve many independent module instances, versions, projects and integrations. Administrators need to understand availability, failures, performance and dependency impact without requiring infrastructure-level access for ordinary module diagnostics. ADR-006/007/009/013/015–023 govern authorization, audit, module scope, runtime isolation and limits, lifecycle, versioning, trust, data, communication, configuration, secrets and UI. These requirements remain binding.

## Decision

Adopt Hybrid Governed Observability (Option C), accepted by the maintainer in Discovery 03, question 11.

### Observability Engine and Operational Center

Provide a common logical Observability Engine for Native, Declarative and Developer modules, with shared telemetry and health contracts. Include a built-in, permission-filtered Operational Center for instance health, operational metrics, diagnostic logs, correlated operation traces, dependency impact, alerts and controlled diagnostics. The local baseline must work in self-hosted and offline installations without a mandatory external monitoring service or transmission to a central AltCloud server. Support optional governed integrations with external monitoring systems; concrete integration protocols and products remain open. Logical components do not mandate particular services, databases or deployment topology.

Collect trustworthy platform-observed signals where possible. Platform instrumentation provides common baseline information, including for declarative modules; custom module telemetry and specialized health checks use governed contracts, validation, limits and granted capabilities. Distinguish platform observations from module-reported information. A module assertion cannot override contradictory platform evidence. Derive and verify source identity and scope in the platform; reject impersonation or spoofed instance metadata. Record applicable organization/project context, instance and module version, source, timestamp, signal type and severity, and correlation context where appropriate. Exact schemas and metadata granularity remain open.

### Module health and dependencies

Separate administrative lifecycle state (ADR-016) from observed technical health. Conceptually distinguish healthy, degraded, unhealthy, unknown (insufficient or stale evidence), and not applicable (ordinary operations not expected). These names and exact aggregation rules are illustrative, not finalized enums. An intentionally disabled instance is not inherently an outage; stale positive observations cannot establish present health. Health cannot activate an instance, override a security suspension or grant authorization.

Assess eligible instance functions and applicable components such as runtime, UI, storage, dependency bindings, event processing, integrations, configuration and resource limits. Health checks must be bounded and avoid unintended business side effects or policy bypass; use authorized operations and scoped capabilities. Distinguish technical readiness from granted access rights. Resolve dependency health and potential impact at the concrete instance level, including required versus optional dependencies: unavailable optional dependencies can degrade associated features, while required dependency failures prevent affected operations from proceeding unsafely. Respect approved binding and lifecycle policies. Do not equate observed symptoms or correlations with a proven root cause. Show observation freshness and uncertainty.

Use applicable health observations in governed rollout and recovery checks (ADR-018); exact gates and thresholds remain open. Loss of telemetry must not falsely report healthy status or waive required deployment/security checks. Diagnostic failures should not unnecessarily stop otherwise authorized business functions. Recognize that total installation failure may not be observable internally; external monitoring may complement the local baseline.

### Metrics, logs, traces and limits

Support appropriate measurements of operation volume, response time distributions, errors, queues, integration health, resource usage and limit violations. Distinguish accurately attributed per-instance usage from shared runtime or infrastructure measurements; do not claim precise attribution without evidence. Provide protected structured diagnostics and correlation across synchronous operations, service calls and asynchronous events under ADR-021, including source, affected instance and version. Correlation metadata is not authority.

Bound telemetry volume, message size, label cardinality, storage, rate and diagnostic execution to contain overload from individual modules. Make diagnostic data loss, throttling or stale observations visible to authorized operators. Sampling and retention policies may apply to diagnostic signals, not to mandatory audit events. Retention and failure semantics of the audit system remain open under ADR-009.

### Alerts, incidents and operational actions

Support authorized, policy-governed organization and project alert rules based on observed health and metrics. Provide conceptual support for grouping/deduplication, acknowledgment and resolution of operational incidents to avoid alert floods. Respect organization-mandated policies, recipient authorization and currently approved destinations; maintenance windows may suppress appropriate planned-outage notifications but cannot disable mandatory audit or security enforcement. Exact thresholds, incident state model, notification channels and escalation policies remain open.

Separate diagnostic discovery/read permissions from operational action permissions. Expose only actions supported by the actual runtime and allowed by current lifecycle, capability, scope, user/system identity and mandatory policy. Examples include bounded diagnostics, reload or restart where supported, authorized retry and recovery options. A diagnostic read grant is not authority to change configuration, restart, replay or remove a security block. Retry and recovery must respect current authorization, compatibility, idempotency and existing governance (ADR-016/018/021/022). Record mandatory action/denial/audit events. Do not assume universal per-instance restart, automatic repair or rollback; automatic recovery authority and mechanisms require separate decisions.

Support authorized export of minimized, sanitized support bundles for troubleshooting. Exclude raw secrets, credentials, tokens, confidential configuration and unnecessary business or personal data; provide a way to inspect contents before external sharing. No automatic external disclosure. Apply separate export permissions and mandatory audit.

### Security, privacy and audit separation

Treat telemetry, logs, traces, alert details, dependency graphs, diagnostics and support bundles as protected resources. Apply server-side default deny, explicit denies, scope and resource-level checks, including discovery, queries, search, aggregation, notification, export and operational actions. Organization administration is not blanket access to restricted projects; do not introduce a privileged access exception. Do not reveal inaccessible instance metadata through aggregate counts, graphs, errors or notifications. Modules cannot directly access other modules' telemetry; any authorized access uses governed contracts. Telemetry collection and internal monitoring identity do not grant unrestricted business-data access.

Validate and minimize diagnostic data at collection and presentation; do not record raw secrets, unnecessary personal data or unrestricted request payloads. External telemetry export is separately configured and authorized for approved destinations and permitted information, with governed credential use under ADR-017/022. Do not grant arbitrary network access. No mandatory external telemetry service.

Central Audit System (ADR-009) is independent of diagnostic observability. Required audit events, including administrative actions, mutations, denials and exports, remain mandatory and cannot be sampled away, replaced by logs, suppressed through maintenance or disabled by telemetry failure. Keep separate access and retention/failure policies; the exact mandatory audit delivery, retention and failure behavior are still open.

## Rationale and consequences

Option A (external-only observability) limits local complexity but makes standalone administration and scope-aware operational diagnostics harder. Option B (fully integrated observability) maximizes local integration but risks unnecessary duplication of external monitoring capabilities. Option C provides a usable local baseline and governed extension to external infrastructure. It requires telemetry validation, health and diagnostics contracts, access controls, resource limits and isolation of monitoring failures. The objective is operational visibility, not building a replacement for every general-purpose monitoring platform.

Examples in discovery (fictional organization, sample health indicators, operation trace, dependencies, alert settings, charts, support bundle and UI mockups) illustrate the architecture. They are not adopted thresholds, actual data, finalized layouts or implementation specifications.

## Open details

Telemetry schemas, formats, protocol/SDK and metric/log/trace backends, exact integrations and their 1.0 coverage, instrumentation and attribution mechanics, health states, intervals, freshness and aggregation, rollout health gates, quotas and overload handling, retention and sampling, export/redaction mechanics, alert channels, thresholds, escalation and incident model, runtime-specific recovery and automated remediation, detailed Operational Center UI, and performance/availability targets (including SLAs/SLOs) remain open. Audit retention, integrity, delivery and failure behavior remain distinct outstanding decisions under ADR-009. No technology stack, privileged access exception, compliance or implementation progress is established.

## Proposed verification cases

- An active healthy instance reports fresh verified observations; an optional failed dependency degrades only affected functions; a required failure prevents unsafe operations. An intentionally disabled instance is not treated as an outage; stale or missing telemetry is unknown.
- Reject spoofed source or instance context and unreliable module health assertions that contradict platform observations. Correctly distinguish independent instances and versions, and shared versus attributed resource usage.
- Deny unauthorized cross-project diagnostic reads, search, exports and actions; prevent disclosure through aggregate values, dependency graphs, alerts or traces. Deny direct ungoverned cross-module access.
- Enforce collection and resource bounds under a telemetry flood; report degraded monitoring or diagnostic data loss without bypassing mandatory audit.
- Preserve mandatory auditing when diagnostic sampling, maintenance or observability failures occur; never retain raw secrets in diagnostic signals, audit or support bundles.
- Require distinct current authorization for restart/reload, retry/replay and support export; deny attempts to override a suspension or replay after revocation. Handle failed restart and unavailable recovery without unsafe lifecycle changes.
- Group repetitive alerts and apply permissible maintenance suppression only to notification classes consistent with policy. External exports require approval/configuration and allowed destinations.
- Exercise local monitoring offline without a central service; verify failure of an optional external monitoring integration does not invalidate local operation or make stale observations current.

These are proposed tests, not executed results.
