# Testing preferences

## Prefer

- Clean, focused tests that cover real behavior and expected errors without unnecessary cases.
- Tests in the layer that owns the behavior: agent behavior in agent tests; Channel tests for transport behavior; persistence coordination in the owning layer's tests.
- Related assertions, including captured-log assertions, in the relevant existing test file rather than separate files without a clear need.
- Req's built-in `Req.Test` facilities for Req HTTP clients.
- Test-local stubs and fixtures when practical. When shared support is justified, keep it generic and reusable.
- Ordinary log capture using the application's formatter; add custom capture options only when the assertion actually requires them.

## Avoid

- Production behavior or alternate implementation paths added solely to make tests convenient.
- Redundant support modules, unnecessary test fragmentation, and tests that merely mirror implementation details.

## Clear scenarios and techniques

Preferences clarified during the ConversationServer test review on 2026-11-06:

- Each test should communicate what is being tested, why its setup exists, and what its assertions prove.
- Match the description to the actual behavior and assertions. Do not claim stronger guarantees than the test establishes.
- Separate unrelated behaviors. Keep multiple assertions together when they establish one coherent lifecycle scenario, such as a crash followed by successful recovery.
- Keep the important setup, action, and outcome visible in the test body. Do not hide an entire workflow inside a helper merely to reduce line count.
- Explain artificial timing, injected events, and failure simulation beside the relevant lines. Comments should explain why the technique is needed, not repeat the code.
- Apply [coding style](style.md) to tests too. Follow [naming guidance](naming.md), including the distinction between starting asynchronous work and completing it.

### Example: reattachment mixed with event filtering

The original description was:

```text
reattachment restores progress and ignores stale or private events
```

Its body paused generation, injected an old-request completion, injected thinking text and visible text, detached and reattached, checked the snapshot, and resumed generation.

Uzair questioned why filtering appeared in a reattachment test. These are independent rules, so they were separated into:

```text
reattaching during generation returns the text streamed so far
completion from an old request does not finish the active response
thinking deltas are neither forwarded nor included in visible progress
```

### Example: explain what is paused and why

`blocked_response(server)` was unclear: Uzair asked why content could be sent while the process was blocked. Only the model-request task was paused; ConversationServer remained responsive. The test injected events directly into ConversationServer to test its handling independently of model timing.

The pause prevents the fast fake model from completing before reconnection is tested. The clearer helper and call-site comment are:

```elixir
# Keep generation unfinished so reconnection happens while an answer is streaming.
{request, model_task} = start_paused_response(server)
```

Explain which process pauses, which remains responsive, and why the scenario needs this control. Do not imply that production normally pauses generation this way.

### Example: helpers should not conceal the main action

`assert_restored_answer(server)` configured the model, submitted a question, waited for completion, checked persistence, and inspected model context. Its name looked like a simple assertion, but it hid most of the recovery scenario.

Keep the follow-up request and its completion visible in each recovery test. Share repetitive fixtures or pure transformations, such as extracting a transcript, when that helps readability.

### Example: separate attachment from synchronization

`ConversationServer.attach(server)` was used both for subscription/snapshots and just to wait until an injected event had been handled. Use attachment when it is part of the scenario. When only synchronization is intended, use an explicit barrier such as `:sys.get_state(server)` and explain its purpose where needed.

For messages sent by the test to the same server, that barrier can establish that an earlier injected event was handled before a negative assertion. Do not assume it synchronizes events sent by unrelated processes.

### Example: describe only what the test proves

- Launching several lookups against an existing server does not test racing to create a missing server.
- Sequentially submitting commands while generation is paused checks busy rejection, not simultaneous admission races.
- Reading the database after receiving completion verifies availability at that point; it does not by itself prove that commit preceded sending the event.
- Raising PostgreSQL errors for selected writes simulates those write failures, not a stopped or disconnected database.
