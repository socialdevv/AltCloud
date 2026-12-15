# ADR-013: Minimal Core and First-Class Modules

Status: ACCEPTED — 2026-12-15

## Decision
All business functionality is delivered as independently activatable first-class modules. Official modules use the same foundational Module Engine contracts as external modules. Identity, authentication, authorization, central audit, organization management and the Module Engine remain mandatory core capabilities. Employee Directory is distinct from core account administration.

## Consequences
Modules must respect central authorization, auditing and project boundaries. Activation is subject to organization availability and dependencies. Logical modularity does not mandate microservices. Runtime isolation, packaging, dependency resolution, migration and SDK details remain OPEN.
