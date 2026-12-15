# ADR-016: Module Lifecycle Management & Governance

Status: ACCEPTED
Date: 2026-12-15

## Decision

Separate package installation, availability and instance activation. Organization administrators govern the registry, package review, approval, installation and availability. Authorized project administrators manage instances of approved modules. Trusted official distribution may bypass manual review, not security policy.

Package lifecycle vocabulary: Imported, Pending Review, Approved, Installed, Deprecated, Blocked, Uninstalled. Instance vocabulary: Draft, Active, Maintenance, Disabled, Suspended, Archived, Deleted. Organization security suspension cannot be reversed by project administrators. Availability policies support Globally Available, Selected Projects, Approval Required, Organization Only, Restricted and Mandatory; mandatory instances cannot be independently disabled by project administrators. These are conceptual policies, not necessarily mutually exclusive enum values.

Disable, suspend and uninstall retain data by default; archive allows controlled historical access subject to retention. Purge is a separate authorized, confirmed operation with dependency and retention checks. Audit all lifecycle changes. Exact state transitions, policy composition and deletion semantics remain open.
