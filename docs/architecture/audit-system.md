# Central audit system

ADR-009 is normative. Record critical events regardless of configuration; allow extended ordinary reads, navigation and search to be configured. Sensitive reads and downloads/exports are mandatory. Projects may tighten policy. Audit viewing/export is itself audited.

Proposed event fields: event ID, schema version, UTC timestamp, actor type/ID, organization/project/module context, action, resource type/ID, result, request correlation ID, reason and safe before/after references. Actors include users, service accounts, integrations and system jobs. Do not store credentials, tokens, secrets or unnecessary personal data.

Separate version history from audit history. Restore operations produce new events. Application-level append-only does not protect against privileged infrastructure tampering. External sinks and cryptographic integrity checks are planned directions. Retention, partitioning, failure semantics and transactional guarantees remain OPEN.

ADR-024 distinguishes diagnostic observability (metrics, logs, traces, health and operational alerts) from mandatory audit. Diagnostic sampling, retention, throttling, maintenance notification suppression or monitoring outages never replace or waive required audit records. Administrative diagnostic actions, denials and exports remain subject to ADR-009. Audit delivery and failure behavior remain open; no new audit retention or integrity guarantee is introduced.
