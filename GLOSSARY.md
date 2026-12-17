# Glossary

- Organization: the single organization served by an installation.
- Project workspace: a separately governed workspace within the organization.
- Core: mandatory system capabilities, not independently disableable business features.
- Module Engine: mandatory core capability governing business modules.
- Module definition: reusable description of a module.
- Module installation: availability of a module in an organization.
- Module instance: concrete activation in a workspace.
- ADR: architecture decision record.
- SCIM: System for Cross-domain Identity Management.
- Source of truth: authoritative source for a particular attribute.
- Audit log: append-only application-level record of auditable events.

- Data Engine: common governance for managed storage, dedicated storage and external data adapters (ADR-020).
- Query: an operation requesting information through a service contract.
- Command: an operation requesting a particular action through a service contract.
- Business event: a notification of an occurrence, distinct from an audit record.
- Contract Registry: permission-filtered catalog of module communication contracts.
- Event Bus: governed asynchronous publish/subscribe communication.
- Idempotent processing: repeated handling of the same operation or event avoids unintended duplicate effects.
- Correlation ID: identifier associating related operations; causation identifies the direct predecessor. Neither grants authority.

- Configuration Engine: shared module configuration governance, validation, inheritance, effective settings and revision lifecycle (ADR-022).
- Effective configuration: authorized resolved settings for an instance, subject to all current mandatory policies.
- Configuration revision: attributable version of published settings, distinct from a module version and audit record.
- Secrets Manager: central governance for protected credential storage, references, bindings, use, rotation and revocation.
- Secret reference: non-secret identifier for a protected credential; possession alone does not grant access.
- Secret binding: authorized association between a credential and an operation or integration in its allowed scope.
