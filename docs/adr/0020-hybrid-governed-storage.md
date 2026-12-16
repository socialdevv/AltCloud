# ADR-020: Module Data Ownership, Isolation & Storage Contracts

Status: ACCEPTED
Date: 2026-12-16

## Decision

Adopt Hybrid Governed Storage Architecture (Option C). The organization controls its business data; each module instance defines an independent logical data boundary. Module definitions specify data contracts and migration rules. AltCloud provides common Data Engine governance for authorization, isolation, validation, lifecycle and audit.

Support Managed Storage as the foundation for declarative modules, governed Dedicated Storage for specialized needs, and External Data Adapters through approved integrations and capabilities. Dedicated storage does not imply a separate physical database. External adapters do not grant unrestricted network access. No unmediated cross-module storage access is permitted; use versioned service and data contracts. Dependencies do not grant access. Enforce applicable user or limited system identity authorization, module capabilities, scope boundaries and explicit denies under ADR-006, ADR-015 and ADR-017.

Data lifecycle is independent of package lifecycle: retain data by default on disable or uninstall; purge requires separate authorization and checks under ADR-016. Restore access only with compatible versions or safe migration paths. Migrations must respect independently pinned instance versions under ADR-018.

## Consequences and open details

Physical isolation, database engine, ORM, schema format, file storage, cross-module transactions, sharing rules, backup formats and recovery mechanics remain open. Example storage assignments and prototype controls are illustrative, not specifications. No privileged access exceptions are introduced.

## Proposed verification cases

Allow authorized own-instance access; deny unauthorized cross-project access, direct cross-module table access, missing capabilities and explicit denies. Retain data on uninstall. Verify migration isolation between instances and controlled external adapter failure without security bypass. Tests are proposed, not executed.
