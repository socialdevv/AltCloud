# ADR-003: Permission Inheritance

Status: ACCEPTED — conceptual decision

## Decision

Use hybrid inheritance. Organization administrators can administer projects within their authority without automatically reading project business data. A special Organization Owner / Super Admin has broad installation authority.

## Consequences and unresolved details

The precise Owner bypass rules for highly restricted projects and emergency access remain open; do not assume unrestricted routine data access is compliant.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
