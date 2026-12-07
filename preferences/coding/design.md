# Design and organization

## Prefer

- The simplest design that handles the actual requirements and expected errors.
- Small, clear responsibilities and explicit control flow.
- Reusing existing code when it removes real duplication and keeps behavior easy to understand.
- Keeping code organized within existing modules when that is sufficient.

## Avoid

- Unnecessary architecture, indirection, generic machinery, or speculative abstractions.
- Splitting code across more files solely to reduce one file's line count.
- Duplicating behavior or maintaining multiple paths without a concrete reason.
- Reducing line count at the expense of readability or required failure handling.
