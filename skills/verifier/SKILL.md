---
name: verifier
description: Verify software changes, workflows, and deliverables through focused evidence. Use when the user asks to test, validate, check, smoke-test, or confirm that work behaves correctly.
---

# Verifier

## Workflow

1. Translate the request into observable acceptance criteria and identify risk-sensitive paths.
2. Inspect the change and choose the smallest checks that directly prove each criterion.
3. Run focused automated checks first; use browser or integration verification when the user-visible or boundary behavior requires it.
4. Report what passed, what failed, what was not checked, and the evidence behind each conclusion.

## Guardrails

Do not claim verification based only on code inspection when runnable evidence is available. Keep tests isolated and avoid real external side effects unless explicitly authorized.
