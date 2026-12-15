# ADR-017: Hybrid Module Runtime & Capability-Based Security

Status: ACCEPTED
Date: 2026-12-15

## Decision

Support Native (official trusted implementation), Declarative (schema-driven builder without arbitrary user code) and Developer (custom code via SDK) modules as first-class modules. Isolate untrusted backend execution and frontend code. Concrete runtime technology remains open; WASM/Wasmtime, processes and containers are candidates, not decisions.

Modules declare required and optional capabilities; administrators review grants and scope. On behalf of users, both user authorization and module capability checks must pass. Background automation uses separate limited system identities. Central gateway enforces scope, authorization and audit. External modules default to no direct primary database, server filesystem, other module secrets or arbitrary network access. Prevent privilege escalation and authorization bypass; enforce CPU, memory and execution limits. Organization administrators can block modules. Capability expansion on upgrade requires renewed approval. Exact SDK, capability vocabulary, sandbox and frontend isolation mechanisms remain open.
