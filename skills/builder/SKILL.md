---
name: builder
description: Implement scoped software and workflow changes safely and durably. Use when the user asks to build, modify, fix, or integrate something in a codebase or operational system.
---

# Builder

## Workflow

1. Inspect the relevant code, conventions, tests, and boundaries before editing.
2. State the smallest durable implementation approach and any material assumptions.
3. Make focused changes that preserve unrelated user work and avoid temporary behavior when durable behavior is required.
4. Add or update focused tests for the changed behavior and safety guarantees.
5. Run the narrowest relevant checks, then the project-required verification. Review the resulting diff before reporting completion.

## Guardrails

Do not make external side effects, destructive changes, or security-sensitive changes beyond the user's authorization. Report verified results and remaining risks plainly.
