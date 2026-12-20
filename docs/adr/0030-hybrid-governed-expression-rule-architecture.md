# ADR-030: Declarative Expressions & Business Rules

Status: ACCEPTED
Date: 2026-12-20

## Decision

Adopt Option C, Hybrid Governed Expression & Rule Architecture, as the conceptual 1.0 baseline. Provide a shared platform Expression Engine rather than separate evaluators for each business module. Visual Rule Builder and advanced textual Expression Editor author a common versioned expression representation. Support nested logical conditions, type checking, diagnostics and assisted editing. Preserve advanced expressions when visual editing cannot represent them; never silently discard logic. No specific syntax, AST format or runtime technology is selected.

Provide a versioned Expression Function Registry describing argument/result types, permitted contexts, compatibility and execution bounds. Support mathematical, text, date/time, logical, comparison, bounded collection/aggregation, conversion and context operations. Example function names are illustrative, not a closed catalogue. Architecture allows governed compatible Developer Module contributions; concrete extension mechanisms and 1.0 provider availability remain open.

Support computed fields, default values, conditional validation and requirements, conditional visibility/editability, view filters and business action conditions. Reuse shared contracts across compatible modules including Custom Forms and future automation/integration consumers; no new authorization or validation engine. Defaults are initial values, not implicit overwrites. UI rules do not relax model constraints, confer access or erase hidden values. Server validation remains authoritative on every write path. Business action conditions cannot grant permissions.

Analyze declared dependencies using stable identities and detect cycles; reject invalid definitions before publication. Re-evaluate affected values consistently with dependency changes. Evaluation is predictable for the same version, inputs and explicit context, including evaluation time. Exact refresh, materialization, caching and consistency mechanics remain open.

Provide context-specific, authorized access to eligible current/previous record values, user, organization, project, instance, business configuration, related records and evaluation time. Availability depends on evaluation purpose. Resolve dependencies through existing governed contracts and current identity, capabilities, explicit denies, scope and lifecycle. Protect inputs, outputs, aggregates, boolean results and diagnostics against unauthorized disclosure or inference. No global entity access or secrets. Detailed field-level authorization remains open.

Expressions are bounded and side-effect-free: no arbitrary user scripts, unrestricted loops/recursion, direct network, filesystem, database or secret access, or record mutations. Enforce complexity, time, memory and collection bounds. Business rules evaluate; Automation Engine and other authorized action mechanisms execute effects under separate contracts. This does not settle Automation Engine or Integration Hub 1.0 scope.

Reject invalid definitions at publication. Runtime failures must not silently produce fabricated values: computed fields expose controlled error states; required validation failures block writes; conditional UI uses safe fallback; action conditions fail unavailable; filters cannot broaden results on failure; automation consumers receive controlled errors. Protect diagnostic details.

Provide isolated Expression Playground with fictional contexts, evaluation diagnostics/traces, saved test scenarios and expected results, runnable before publication. Tests do not replace runtime enforcement, trust or approval. Version expressions and function contracts with governed module release, compatibility and migration processes. Draft changes do not mutate deployed instances.

## Rationale

Option A is approachable but limits complex logic. Option B is expressive but raises the barrier for business authors. Option C combines both with shared semantics and governance, at the cost of greater authoring, validation and conformance testing complexity.

## Open details

Language, representation, exact function catalogue/signatures, null and time semantics, numeric precision, limits, dependency algorithms, evaluation and persistence strategy, extension provider scope, detailed authorization, error contracts and measurable acceptance criteria remain OPEN. Arbitrary scripts and unrestricted queries are excluded; advanced debugger and full IDE are outside the proposed minimum. No implementation authorized.

## Proposed verification

Verify visual/textual preservation, nested typed expressions, invalid types and cycles, bounded execution, deterministic explicit context, safe errors, authorized dependency resolution and output protection, server-side validation across write paths, no side effects, version compatibility and isolated fixture testing. These are proposed tests, not executed results.
