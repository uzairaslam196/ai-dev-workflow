# Code style

## Prefer

- Clear, organized code with a straightforward reading order.
- Named intermediate values when they make a transformation easier to follow.
- Consistent pipe operations in Elixir when expressing a sequence of transformations.

## Avoid

- Nested function calls for transformations or helper results. Do not write one function invocation inside another when an intermediate value or a pipeline makes the steps explicit.
- Dense expressions or extra helper functions introduced only to make a line look shorter.

The user explicitly disliked this example:

```elixir
Map.put(snapshot(state), :history, history)
```

Prefer named steps:

```elixir
current_snapshot = snapshot(state)
Map.put(current_snapshot, :history, history)
```

Or a clear pipeline:

```elixir
state
|> snapshot()
|> Map.put(:history, history)
```

Choose the form that makes the code easiest to read. Use meaningful names rather than compressing multiple steps into one expression.

## Pipeline starting point

Prefer starting a transformation pipeline with its input data. Avoid calling a
function first and piping its result into only one subsequent function:

```elixir
# Avoid
Jido.AI.Context.new(system_prompt: system_prompt)
|> Jido.AI.Context.append_messages(messages)
```

Include both transformations in a data-first pipeline:

```elixir
[system_prompt: system_prompt]
|> Jido.AI.Context.new()
|> Jido.AI.Context.append_messages(messages)
```

Or use explicit intermediate assignments:

```elixir
jido_context = Jido.AI.Context.new(system_prompt: system_prompt)
jido_context = Jido.AI.Context.append_messages(jido_context, messages)
```

This preference refines consistent pipe usage: choose the data-first pipeline or
named steps instead of adding a single pipe after an initial function call.

## Approved example: ConversationServer

On 2026-11-05, Uzair explicitly approved the Astra-written `ConversationServer`
style: neat, clean, organized code with consistent pipe operators. He said it
matches how he writes and asked future agents to use it as a reference.

Describe this style as **explicit state transitions with readable pipelines**:

- Organize a module in a straightforward reading order: public API, callbacks,
  then private functions supporting the workflow.
- Use pattern matching and guards to make the case being handled visible in the
  function head. Keep related clauses together.
- Let callbacks and workflow functions show the sequence of steps clearly.
  Use small, focused functions with names that describe their actual purpose.
- Pass state through a pipeline when each step returns the next state. The flow
  should read from top to bottom without mentally unpacking nested calls.
- Use named intermediate values and explicit `case` branches when a result must
  be inspected. Do not force branching or unrelated operations into a pipeline.
- Keep success and expected-error handling easy to find. Favor readable code
  over clever expressions, dense one-liners or extracting helpers merely to
  shorten a function.

This excerpt from the approved implementation illustrates the style:

```elixir
defp handle_event(%Event{kind: :request_completed, data: %{result: text}}, state) do
  state
  |> finish_execution()
  |> put_in([Access.key(:request), :text], text)
  |> put_in([Access.key(:request), :outcome], :answer)
  |> persist_outcome()
end
```

The function head identifies the event and extracts its data. The body then
shows the state changes and persistence step in execution order. Each operation
has a clear purpose; the reader can follow the workflow directly.

Reference file:
[Streaming-chat worked example](../../examples/README.md#1-streaming-chat-make-the-action-and-ownership-clear)

The excerpt preserves the approved style even if that file changes. This is a
style reference, not a requirement to copy its architecture, persistence policy,
function names or framework into other projects. The Astra attribution records
which example the user liked; it is not a model-selection instruction.
