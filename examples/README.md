# Worked examples

These examples explain how I work with the agent and what changed as a result. The first three summarize private project records. The fourth links to public code. Historical checks were not rerun when preparing this repository.

For an example that connects daily conversations to a tool I use, start with [my knowledge workflow, Mac app, and recurring discovery schedules](knowledge-and-schedules.md).

## 1. Streaming chat: make the action and ownership clear

**Context:** a Phoenix Channel forwards commands to a conversation owner, which asks Jido to generate a reply and later persists the outcome through a database context.

The original name was:

```elixir
ConversationServer.respond(server, message_id)
```

I questioned it because this component receives commands and sends updates in opposite directions. The function starts generation for an already-saved message; it does not send a completed reply to the browser.

The clearer name became:

```elixir
ConversationServer.process_pending_message(server, message_id)
```

That reasoning is retained in [the naming preference](../preferences/coding/naming.md), including the distinction between accepting work and completing it asynchronously.

I also questioned a reconnection test that mixed restoring progress with filtering old/private events. The lasting rule is to give independent behaviors separate tests, keep the main action visible, and explain why a test pauses a model task or injects an event. A title should not claim more than its assertions establish.

The approved implementation style makes a state transition readable in order:

```elixir
defp handle_event(%Event{kind: :request_completed, data: %{result: text}}, state) do
  state
  |> finish_execution()
  |> put_in([Access.key(:request), :text], text)
  |> put_in([Access.key(:request), :outcome], :answer)
  |> persist_outcome()
end
```

This is a style excerpt, not a standalone implementation. The project chose a conversation owner for subscriptions, admission, active progress, and persistence outcomes, while Jido handles model execution. If saving fails after generation, the owner retains the answer and supports an explicit save retry without generating it again. That is a project design choice, not a limitation of Jido or a universal architecture rule.

**Evidence inspected:** current source, tests, the design document, preference files, and selected discussion history. The project is private; these fragments and summaries do not provide independently runnable evidence of the full app.

## 2. Food-delivery app: prove which environment was checked

**Context:** larger customer, restaurant, and operations features were developed in persistent worktrees. A separate directory alone did not establish isolation of databases, cookies, reload behavior, or evidence.

The project's workflow developed safeguards around those concrete risks:

- Worktrees have separate database names, ports, build artifacts, and uploads.
- A wrapper selects the worktree environment for test and server commands, avoiding accidental use of the main databases.
- Customer and staff use distinct hosts because ports alone do not isolate cookies.
- Final checks record source manifests, and browser acceptance is performed against the intended source.
- Evidence lives outside disposable workspaces and survives cleanup.

The historical walkthrough exercised an order from customer checkout through restaurant preparation, manual rider assignment, delivery, cash recording, feedback, and support. It also tested responsive layouts and reload behavior.

The report kept its limits explicit: SMS was mocked, people and orders were fictional, physical delivery and cash transfer were not tested, and an unattributed browser console error remained unresolved. Recording cash receipt in the application did not establish money movement.

**What this says about my workflow:** I want the agent to verify a complete user journey and identify what its evidence establishes. When a recurring environment problem is discovered, I prefer a focused fix to the verification setup.

**Evidence inspected:** project instructions, verification skill, local-development guide, and November 2026 reports. No production-readiness or current-suite claim is made here.

## 3. Clariex launch: publish the agreed change

**Context:** the adviser homepage and waitlist launch needed a coherent experience, including closed sign-in/application routes, public privacy and SEO pages, and existing sessions.

I asked to discuss the direction first, corrected product wording, then authorized implementation and deployment. The agent implemented the launch access gate, checked route behavior and responsive presentation, and deployed a clean archive of the selected commit while leaving unrelated local work out.

The checks covered more than removing a sign-in button: direct entry routes, existing signed-in users, a LiveView page connecting after access closed, and the public routes that still needed to function.

The historical release record identified commit `014c378` and post-release checks of affected live routes. It left Search Console submission and broader regional SEO outside the completed scope. This example does not claim those open tasks were subsequently completed or that the current site has been reverified here.

**Evidence inspected:** selected discussion and release history, committed diff, access-gate tests, and architecture instructions. The public product is [clariex.ai](https://clariex.ai/); it is a product link, not a public source-code audit.

## 4. ZAQ: a public contribution

[PR #958 — `feat(workflows): support workflow context window`](https://github.com/www-zaq-ai/zaq/pull/958) was authored from my GitHub account and **merged on 24 November 2026**.

The public diff changes workflow context handling and the step runner, with tests in the workflow, runner, and search-context layers. It provides an inspectable example of work in an existing Elixir agent codebase.

During a follow-up helper refactor, the remote branch advanced while a local amendment was being prepared. A lease-protected push rejected overwriting the new remote work. The change was then replayed as a forward commit. The unrelated local Compose edit was preserved.

The recorded helper-refactor check was formatting; tests were not run for that specific follow-up. The presence of test changes in the merged PR should not be confused with proof that the follow-up session reran them.

**Evidence:** public PR metadata and changed-file list were checked on 7 December 2026. The follow-up workflow description comes from contribution history. The [public diff](https://github.com/www-zaq-ai/zaq/pull/958/files) is available for independent review.
