# ADR-023: Module UI Integration, Navigation & Extension Points

Status: ACCEPTED
Date: 2026-12-18

## Context

AltCloud must present a coherent application across Native, Declarative and Developer modules while supporting independently configured, scoped and versioned instances. Modules need full views, navigation and controlled contributions to other views without assuming a shared implementation or bypassing the platform's security boundary. ADR-006/007/009/013/015–022 remain binding: central authorization and audit, module instance boundaries, lifecycle and capability checks, compatibility, package trust, data and communication contracts, configuration and secrets governance.

## Decision

Adopt Hybrid Governed UI Architecture (Option C), accepted by the maintainer in Discovery 03, question 10.

### Application Shell and rendering

The platform owns a common Application Shell for organization/project context selection, global navigation, profile and session handling, shared system surfaces (including search and notifications), themes, trusted system messages and module view hosting. The shell mediates navigation and owns trusted platform UI; modules cannot replace or impersonate shell controls or system messages. The exact visual layout, route format and detailed global surface contracts remain open.

Support both Declarative UI (validated schemas rendered by the platform; no arbitrary user code) and Custom UI (module-supplied interface, including complex editors and visualizations). A module can combine both, e.g. a custom business view and a generated settings form. Native, Declarative and Developer modules use the common integration contracts; all untrusted frontend code must be isolated under ADR-017. Package trust alone does not grant authorization or permission to bypass required isolation. Validate UI declarations during package verification without executing module code (ADR-019).

The governed UI integration boundary mediates communication with custom frontends through validated, allowed operations and platform-verified context. Untrusted frontends must not directly access platform session credentials, secrets, other modules' UI or internal data, or modify global UI or perform unrestricted network access. User actions are evaluated under the user identity and granted module capabilities; background execution follows ADR-017. Enforce server-side authorization independently on each resource operation. Settings views follow ADR-022, including protected credential references and common validation contracts.

### UI registry, navigation and routing

Provide a central Module UI Registry of validated, versioned UI contribution contracts, with scope-aware instance binding, compatibility, lifecycle and authorization checks. UI Integration Layer is the logical platform boundary for resolving and rendering permitted contributions into the shell and approved host surfaces. The registry and integration layer are logical responsibilities, not a deployment topology.

Support contributions such as full module pages, navigation items, dashboard widgets, contextual actions, detail panels/tabs and settings sections, through appropriate declared contracts. Contributions resolve to specific eligible module instances, not merely module definitions. Preserve independent display names, icons and navigation positions under ADR-015. A single definition may expose multiple distinct module instances in a workspace.

The platform centrally resolves routes to stable instance and view identities; links can identify a resource within the appropriate context without depending on a mutable menu label. Verify applicable organization/project context, lifecycle, user and module authorization, resource scopes and explicit denies for direct links as well as navigation. Filter visible/discoverable UI metadata; exposure of a route, widget, contribution, or contract is not an authorization grant. Navigation visibility and ordinary personalization are presentation controls, not security controls or lifecycle changes. Hiding a menu item does not itself revoke direct access; displaying it does not grant access. Protect project boundaries, including after context switches.

### Extension points

A host view explicitly declares available, versioned extension-point contracts. An authorized contributing module declares compatible actions or view contributions, resolved through governed bindings to the appropriate instances. Expose only the minimal context defined by the contract and permitted for the current identity. Check host and contributing instance eligibility, compatible contracts, applicable scope, explicit binding/authorization, permissions, capabilities, lifecycle and mandatory policies. A contribution cannot arbitrarily mutate the host interface or assume authority over its data.

Separate permission to discover or display a contribution from permission to perform its action. A visible but unavailable action may be shown only when its discovery is permitted. Reauthorize actions on the server under ADR-006/007/017/021, including any calls to another instance; UI integration does not replace the Service Gateway, Event Bus, storage or configuration contracts. No implicit cross-instance/project access arises from a UI binding. Newly required capabilities on upgrades require renewed approval (ADR-018). Missing, inactive, blocked or incompatible optional contributions must not break the host view or yield an insecure fallback.

### Lifecycle, versions, failure containment and consistency

Resolve UI contracts for the actual active and compatible version of each eligible instance under ADR-016/018. Disabled or suspended instances cannot provide ordinary operational views or active contributions. Archived instances permit only controlled and authorized historical access subject to lifecycle and retention rules. Do not execute blocked packages or incompatible UI to make a view available. An individual's authorization or lifecycle change must affect subsequent operations and presentation; re-evaluate current access and clear no-longer-accessible content in controlled views, including on context changes. Do not rely on client-side controls for enforcement.

Contain module, widget and extension failures; the shell and unaffected modules should remain usable. Provide safe failure feedback without leaking restricted information. Audit security-relevant operations, denials, administrative and lifecycle changes using ADR-009; ordinary navigation and reads remain subject to established extended audit policy. Never log secrets.

Establish shared UI standards for theming, typography, common components, accessibility, localization, feedback and responsiveness, applicable to both platform-rendered and custom interfaces. The detailed design system, exact metrics and technical contracts remain open.

## Rationale and consequences

Option A (fully declarative) simplifies consistency and control but limits complex module interfaces. Option B (independent module frontends) provides flexibility at the cost of integration, consistency and governance. Option C combines a coherent shell and declarative renderer with governed custom rendering and explicitly contracted extension points. This requires registry, validation, compatibility, isolation and failure-containment mechanisms, with additional integration testing.

Illustrative example: Employee Directory declares an employee profile action slot. Ticketing contributes a create-ticket action and Asset Management may contribute an assigned-assets panel or action if the host offers an appropriate compatible extension point. Neither gains access to the profile or its underlying resources merely by contributing. In multiple Knowledge Base instances, independent menu labels may refer to different instance identities and permissions. Example names, identifiers, JSON sketches, mockups and prototype toggles are illustrative, not implementation specifications.

## Open details

Exact frontend stack, isolation technique, UI bridge and SDK protocol, manifest and declarative UI schema, route and identifier format, extension contract schemas, slot composition/order/conflict behavior, lifecycle/view refresh and caching mechanics, specific design system, accessibility and performance targets, localization details and the detailed global search, notification and dashboard contracts remain open. No particular rendering technology, framework, microfrontend mechanism or layout is selected. No privileged access exception is introduced. This decision does not start implementation.

## Proposed acceptance tests

- Render declarative and custom views through shared integration contracts; reject invalid declarations and prevent code execution during package verification.
- Resolve two independently configured instances of one module to the correct scoped views and versions; changing a menu label does not change resource identity.
- A hidden but otherwise authorized navigation item remains directly accessible; deny direct links with missing authorization, explicit deny, scope violations or lifecycle restrictions. No unauthorized UI metadata or cross-context stale content is disclosed.
- Render a compatible authorized contextual contribution with minimal allowed context; reject missing instance bindings, incompatible contracts, inactive contributors or missing discovery permission. A discoverable action with missing execution authorization cannot execute, and all execution rechecks server-side permissions and module capabilities.
- Reject attempts by untrusted UI to access tokens, raw secrets, unrelated module data, shell controls or unrestricted operations; record mandatory audit events without secret values.
- Preserve shell and unaffected views when an optional contribution fails or is removed. Recheck permissions on retries, lifecycle transitions, version changes and context switches; historical reads require explicit applicable authorization.

These are proposed tests, not executed results.
