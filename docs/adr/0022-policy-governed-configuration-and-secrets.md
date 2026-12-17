# ADR-022: Module Configuration, Settings & Secrets Governance

Status: ACCEPTED
Date: 2026-12-17

## Context

Native, Declarative and Developer modules need consistent configuration governance across independently versioned instances, without duplicating administrative controls or exposing credentials. ADR-004/006–009/015–021 remain binding: organization policies are mandatory, authorization is server-side, capabilities and instance boundaries are enforced, package trust does not grant access, and all mandatory audit events are recorded.

## Decision

Adopt Policy-Governed Hierarchical Configuration & Secrets Management (Option C).

### Configuration Engine

Provide shared Configuration Engine contracts for all module types. Resolve effective business configuration from the installed module version's definition/defaults, organization settings, project settings (where applicable) and individual instance settings. Distinguish configuration, mandatory policies, individual user preferences, secrets and installation/infrastructure settings. Personal preferences cannot modify shared configuration, security policies or authorization. Infrastructure configuration is not granted to business modules.

Version declarative configuration schemas independently as needed. Each setting specifies its type, default or required value, allowed scopes, override rules, constraints and validation, sensitivity, application requirements and UI metadata as applicable. Permit overrides where authorized, restrictive overrides according to the setting's semantics, and locked settings where mandated by an authorized higher scope. A lower scope cannot weaken mandatory organization or applicable project policies. Do not equate inheritance or schema validity with authorization. Explain effective values and their authorized sources without disclosing restricted information.

Support automatically generated settings forms and custom settings interfaces under the same server-side validation, authorization, scope, isolation, lifecycle and audit contracts. Validate untrusted declarations without executing module code during package verification (ADR-019). Reject invalid proposed values with an appropriate explanation rather than silently accepting an invalid override or guessing the intended value.

Distinguish draft changes from the active effective configuration. Validate proposed changes and assess their impact on affected instances and dependencies before controlled publication or scheduled activation. Support immediate application, reload, maintenance and migration requirements as applicable; simple authorized changes need not involve an additional manual approval stage. Enforce current mandatory security policies even when stored settings become incompatible after a policy update. Conflicting stored settings cannot authorize prohibited operations. Exact policy conflict resolution, emergency enforcement procedures and lifecycle transitions remain open.

Record attributable configuration revisions and changes; support authorized comparison, history and restoration through a new validated revision rather than deleting history. Respect current policies, permissions, compatible schema versions and secret status on restore. History is distinct from mandatory central audit. Support independently versioned instance configurations and safe configuration migrations; do not activate a version requiring unresolved mandatory settings. A configuration change cannot implicitly expand capabilities, secret access or other grants (ADR-017–018).

Support organization-governed configuration templates and permission-filtered import/export with preview and revalidation in the target scope. Normal templates and exports contain no raw secret values. References and bindings to integrations or credentials require authorization in the target environment; importing or cloning a configuration never grants authority. Protected secret backup and recovery are separate from routine configuration export.

### Secrets Manager

Provide a central Secrets Manager with protected, encrypted-at-rest built-in storage suitable for self-hosted and offline operation and architectural support for approved external secrets-provider adapters. Do not require a central cloud service. Concrete encryption, key management, backup, recovery and provider support remain open.

Use protected credential references rather than raw values in ordinary module configuration. Maintain organization, project and module-instance boundaries. A reference, discovered metadata, package trust or dependency does not confer access. Distinguish authorization for discovery of permitted metadata, creation, binding, use, rotation, revocation and access management; exact capability vocabulary is open. Managing or binding a secret does not automatically permit its use or reading its value. Do not grant raw secret disclosure by default; prefer authorized platform-mediated use through trusted adapters without disclosing credentials to module code or UI. Any exception for raw secret access requires a separate explicit decision.

On every use, enforce applicable user or limited system identity authorization, module capability, authorized binding, current secret and instance state, approved operation and destination, scope authorization and explicit denies. Cross-scope use requires explicit authorization and must not weaken applicable policies. Deny unauthorized destinations and prevent arbitrary network access under ADR-017. Do not expose raw values through ordinary settings, manifests/packages, templates, exports, revision history, audit records, events, UI or diagnostics. Restrict access to sensitive metadata, including in impact analysis and dependency listings.

Support stable references and controlled secret revisions, rotation, revocation, dependency/impact analysis, authorized connection checks and auditable lifecycle changes without disclosing secret values. A rotated value may be activated for authorized bindings without changing each instance's reference. Retired or revoked values cannot be implicitly restored by a configuration rollback. Enforce revocation for further platform-mediated use, including retries, and distinguish platform revocation from separately required upstream provider invalidation. Do not promise universal zero-downtime rotation or that already disclosed credentials can be recalled. Handle unavailable providers without bypassing authorization or falling back to an unapproved credential.

## Consequences and open details

The logical Configuration Engine and Secrets Manager do not decide deployment topology, concrete storage or vault technology, schema format, merge/composition algorithms for complex settings, policy conflict handling, application modes' implementation, revision retention, concurrency, secret capability vocabulary, rotation automation, external provider selection and 1.0 coverage, key management, cryptographic algorithms, protected backup/recovery, privileged or emergency access, or detailed approval workflows. All remain open. No new Super Admin or unrestricted raw-secret access exception is introduced. Example field names, templates, schemas, values and UI prototypes are illustrative, not implementation specifications.

## Proposed verification cases

- Accept an authorized valid local override; reject a locked-field override, policy weakening, missing authorization or invalid API input.
- Resolve effective setting sources without disclosing restricted information; keep personal preferences isolated from shared/security configuration.
- Analyze policy impact across affected instances and enforce mandatory restrictions even when stored configurations conflict.
- Publish, compare and restore revisions only when compatible and currently authorized; migrate a single pinned instance without unintended changes to others.
- Reject activation when a required configuration value has no safe migration/default; never grant new capabilities implicitly.
- Import or export authorized settings and templates without raw secrets or implicit access grants; require target-scope validation and credential binding.
- Permit an authorized adapter operation without revealing raw credential values; deny missing capabilities/bindings, unapproved destinations, cross-scope access without authorization, explicit denies, inactive instances and revoked secrets.
- Verify controlled rotation and dependency handling, safe provider failure and current authorization during retries; prevent reactivation of revoked credentials by configuration restoration.
- Verify that secret values never appear in audit, events, diagnostics, ordinary exports, settings history or package payloads.

These are proposed tests, not executed results.
