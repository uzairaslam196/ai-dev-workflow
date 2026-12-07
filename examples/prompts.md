# Requests I use with the agent

These are adapted examples of recurring requests in my work, not verbatim transcript excerpts or mandatory rituals.

## Understand before changing

> Trace the complete user-message flow through the current code. Explain who owns request state, model execution, persistence, and reconnect behavior. Identify unclear responsibilities before proposing changes. Discuss first; don't edit yet.

## Implement an agreed feature

> Implement the agreed user journey using the existing architecture. Read the relevant preferences and project instructions, preserve unrelated changes, and make the state transitions and expected failures explicit. Continue through the required checks and report remaining gaps.

## Challenge the abstraction

> Why do we need this extra module or helper? Show what responsibility it owns and what duplication it removes. Keep the workflow in the existing module if that is sufficient. Don't refactor just to reduce line count.

## Review a test's claim

> Explain exactly what this test proves. Keep the main setup, action, and result visible. Split independent behaviors and explain artificial pauses or injected events. Distinguish starting asynchronous work from its later completion.

## Verify the whole journey

> Walk through the complete customer and staff flow using isolated fictional accounts. Confirm which source and database the app is running. Record what happened and separate mocked integrations, live provider calls, persisted outcomes, and untested behavior.

## Research before committing to a product

> Identify a narrow user and buyer, their recent workaround, competing alternatives, and a reachable distribution path. Separate facts, inferences, and hypotheses. Recommend the smallest experiment that could disprove the idea before building the full product. Use direct web search; use paid data tools only if explicitly requested.

## Release selected work

> Deploy only the agreed committed changes. Preserve unrelated local work. After release, verify the affected routes and user behavior, and report the deployed revision and unresolved gaps.

This last request authorizes deployment for that task. A request to discuss or review does not.
