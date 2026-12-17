# Project model

Projects have independent membership, roles, data, settings, knowledge bases and module instances. No artificial project count limit is intended. Organization administrators make modules available; projects activate approved modules or request additional ones.

Custom project modules are private by default. Authors may request publication to the internal organization registry; administrators review functionality, dependencies, permissions and security. Other projects may request activation. This is not a cross-organization marketplace.

Distinguish module definition, organization installation, project instance, configuration and permissions. Support versioning, pinning, controlled updates and rollback; runtime and migration semantics remain OPEN.

Proposed UI: organization home at root, project workspace routes, persistent header, global search, notifications, profile and context-sensitive sidebar. Route format and visual design are not final.

ADR-023 accepts a shared platform-owned Application Shell with organization/project context, centrally resolved instance-aware navigation and governed UI contributions. Independent instance labels and visibility do not change resource identity or access rights. Resolve direct routes and contributions under current scope, permissions, lifecycle and compatible contracts; changing projects cannot grant cross-project access. The proposed visual layout above, URL format and detailed shared surface contracts remain open.
