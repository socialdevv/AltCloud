# ADR-012: Identity Synchronization and Attribute Authority

Status: ACCEPTED — conceptual decision

## Decision

Use field-level authority per provider and attribute. Support attribute and group mapping, controlled manual overrides, conflict detection, dry runs, mass-change protection, sync history, retries and recovery. Audit synchronization. Local overrides must not bypass authoritative deactivation or security policies.

## Consequences and unresolved details

Define precedence across providers, mapping validation, SCIM scope and conflict recovery. SCIM push timing is controlled by the external provider.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
