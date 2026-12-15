# ADR-018: Governed Multi-Version Management

Status: ACCEPTED
Date: 2026-12-15

## Decision

Support parallel compatible module versions within one installation and independent instance version pinning. Design storage and migrations to avoid unsafe shared-schema assumptions. Use SemVer 2.0.0 for core, modules, SDK and public API contracts, including prereleases. Version numbers alone do not guarantee migration safety.

Organization controls allowed update policies; projects select within those limits: Pinned, Manual, Auto Patch, Auto Minor, Latest Stable, Managed. Support release channels and maintenance windows. Capability expansion requires explicit approval regardless of policy. Organization may mandate security updates by deadline or block vulnerable versions; pins cannot override security policy.

Dependency Engine handles required and optional dependencies, core/API compatibility, conflicts, cycles and installation/update ordering. Bind dependencies to specific instances where relevant. Dependencies never grant data access automatically. Missing optional dependencies disable associated features rather than the whole module.

Update workflow: package integrity/provenance/authenticity verification, compatibility checks, capability diff, impact analysis, recovery point, migrations, health checks, activation or recovery. Audit each stage. Support staged rollout to pilot, extended and full cohorts, with ability to halt before further deployment. Recovery includes code/configuration rollback, data rollback where safe, forward recovery and emergency disable. Disclose migration reversibility and available recovery paths before updates; do not promise universal one-click rollback or lossless restoration of post-update writes.

Exact resolver, storage isolation, migration transaction boundaries, signing/trust model, health gates, retention and recovery mechanics remain open. Governed multi-version management, dependency engine, staged rollout and controlled recovery are accepted 1.0 architectural requirements, not implemented features.
