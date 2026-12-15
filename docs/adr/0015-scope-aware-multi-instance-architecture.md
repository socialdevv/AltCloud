# ADR-015: Scope-Aware Multi-Instance Architecture

Status: ACCEPTED — 2026-12-15

## Decision
Module definitions declare supported scopes (organization and/or project) and instance cardinality policies. Multiple independent instances may exist within a supported scope, subject to the definition policy and organization authorization. Each instance has its own identity, configuration, data and permissions, and may have its own display name, icon, navigation position and automations. Backend enforcement of scope and cardinality is mandatory.

## Consequences
Instance isolation must be enforced by central authorization and data access mechanisms. A definition is distinct from an instance. Exact manifest schema, per-module cardinality, storage isolation and version coexistence remain OPEN.
