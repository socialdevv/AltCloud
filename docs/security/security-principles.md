# Security principles

Default deny, least privilege, server-side enforcement, separation of administration and business data access, explicit delegation and centralized audit. All modules must honor the same authorization and audit requirements. No secrets in audit records. Treat logs as sensitive resources.

Threat model, encryption, key management, backup security, dependency trust, module sandboxing, incident response and infrastructure administrator trust are OPEN. No regulatory certification or compliance is claimed.

ADR-022 requires configuration policy enforcement and governed secret references. Configuration overrides, template imports and history restoration never expand permissions or weaken mandatory policy. Separate secret discovery, binding, use and lifecycle authority. Prefer trusted adapter-mediated credential use without raw disclosure; check current authorization, approved destination, scope and state. No raw secrets in ordinary settings, templates, packages, exports, revisions, events, audit or diagnostics. Concrete encryption, key management and recovery mechanics remain open.

ADR-023 requires governed UI integration and isolation of untrusted frontends under ADR-017. Do not disclose session credentials, raw secrets, unrelated module data or unauthorized UI metadata to modules. Protect trusted shell UI against takeover or impersonation. Navigation, routes, discoverability, renderability and compatible UI bindings are not access grants. Enforce current resource authorization, capabilities, scope, explicit denies and lifecycle policies on the server for actions and data requests, including direct routes, context changes and extensions. Optional UI failures must not weaken security; diagnostics and audit remain protected.
