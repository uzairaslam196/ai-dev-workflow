# Naming and asynchronous operations

- Name functions according to the action they actually perform and the input they operate on.
- When a component handles communication in both directions, make the purpose and direction clear. Distinguish starting work, receiving results, and sending results to clients.
- Distinguish initiating asynchronous work from completing it. Apply this distinction to function names, descriptions, and test names.
- Preserve the architectural context of examples so future agents understand why a name was confusing. This example illustrates naming, not a requirement to use this architecture in other projects.

## Example: processing a saved chat message

Context from the Phoenix/Jido assignment discussion on 2026-11-06:

```text
Browser → Phoenix Channel → ConversationServer (GenServer) → Jido AgentServer
```

- The Channel receives browser commands and forwards updates back to the browser.
- ConversationServer accepts requests, coordinates persistence, and forwards agent events to subscribed channels.
- The Jido AgentServer runs generation and sends response events to ConversationServer.

The original call was:

```elixir
ConversationServer.respond(server, message_id)
```

Uzair found `respond` ambiguous because ConversationServer sits between the channel and the agent. It receives requests from the channel and also sends response events back to it. In this position, `respond` sounds like sending an answer back to the channel/client.

But the function initiates work in the other direction:

```text
Channel requests processing of an already-saved message
→ ConversationServer claims that pending message
→ Agent starts generating
```

Streaming and completion arrive later:

```text
Agent events → ConversationServer → Channel → Browser
```

The approved name is:

```elixir
ConversationServer.process_pending_message(server, message_id)
```

The message is already saved, but generation has not started. The operation starts processing; it does not itself deliver or finish the answer. `resume` would suggest previously started execution, while `first` would obscure that the caller supplies a specific message ID.

## Example: describe initiation and completion separately

The test description was:

```text
process_pending_message completes a saved pending message and reports its persisted answer
```

Uzair highlighted that the function first starts processing, then completion happens asynchronously. The approved clearer description was:

```text
process_pending_message starts generation for saved input; completion includes the persisted answer
```

A test may cover the whole flow, but its description should distinguish the initiating call from the later event it waits for and verifies.
