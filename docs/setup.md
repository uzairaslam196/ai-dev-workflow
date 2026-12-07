# My setup

Snapshot: **7 December 2026**.

## Agent and model

Codex is my default coding agent. I use the desktop app with project chats, repository access, terminal commands, skills, connected tools, and browser/computer interaction when the task needs it.

I also use **Amp with a local runner**, and I am finding it increasingly personalized over time. That is my experience of using the setup; I am not claiming a particular memory implementation or model-training mechanism. A local runner describes where work executes, not a claim that every model request runs offline.

The allowlisted top-level values read from my local configuration were:

```toml
model = "gpt-6.1-sol"
model_reasoning_effort = "medium"
personality = "pragmatic"
```

These are a dated configuration snapshot, not a recommendation for a particular model or proof of which model ran each session. Sessions and environments can select other models. The small [configuration example](../config/codex.example.toml) deliberately excludes account, project, permission, endpoint, and credential settings.

## Application stack

For new applications, my stated preference is **Elixir + Phoenix + LiveView**, with **Jido** for agent systems. PostgreSQL is common in my projects, and I explicitly chose it for the food-delivery app. Existing repositories keep their own stack and conventions.

In practice this gives the agent access to application code, OTP processes, Ecto persistence, LiveView/Channel flows, and project checks. A recurring review question is which component owns the lifecycle, data, or failure being handled.

## Instructions and context

My private setup has a short global `AGENTS.md` pointing to a preference index. The index routes the agent to collaboration guidance on every chat and to coding, design, naming, or testing topics when relevant. Project instructions add local requirements.

This repository exports those topics under [preferences](../preferences/README.md). The arrangement matters more than the folder name: keep a short entry point and read the relevant topic rather than loading every instruction into every task.

Project context can include:

- An architecture map that points to current code and domain boundaries.
- Product scope and decisions, including work explicitly left open.
- Verification reports identifying the checked source and environment.
- Conversation history and memory that help recover the intent behind a change.

Historical context is a starting point. I ask the agent to inspect current source before treating an old result as current behavior.

My **`my_docs`** project makes this concrete. A daily curator reviews accessible histories incrementally, extracts durable knowledge, improves notes, and maintains relationships between ideas. **Knowledge Observatory**, the Mac app built for this project, gives me Workbench, Library, and Connections views plus side-by-side reading. Markdown remains the source of truth. See [the worked example](../examples/knowledge-and-schedules.md).

## Recurring work

I also use schedules for finding relevant people, exploring small businesses, and surfacing job opportunities. They extend my use of agents beyond an interactive coding session: I can return to a shortlist or a maintained knowledge base rather than repeat the same investigation manually.

The inspected Codex configuration includes an active daily knowledge-curation schedule and an active small-business discovery schedule. The business schedule currently runs more frequently than daily. People and job-opportunity schedules are part of my reported setup; this export does not assert that every schedule is managed by Codex or was independently verified here.

Research results, drafts, contacts, and successful outcomes remain distinct. This repository describes the routines; it does not publish private leads or grant new permission to contact anyone.

## Skills

I have custom skills for implementation, review, verification, research, personal planning, and product discovery. Ten portable ones are included in [the skills catalog](../skills/README.md).

There are also project-owned skills. For example, the food-delivery repository has a verification skill describing its own worktree commands, database isolation, multi-role browser setup, and evidence storage. Those details belong with that project. This export describes the approach without copying its application harness.

## Tools and integrations

| Tool or capability | Role in this workflow | Qualification |
| --- | --- | --- |
| Shell, Git, `rg`, Mix | Inspect code, work with diffs, run focused checks and project checks. | Commands depend on the repository. |
| GitHub CLI / connected GitHub tools | Inspect issues and PRs; publish when authorized. | Personal and company identities need to stay separate. |
| Browser / computer use | Inspect layouts and exercise customer/staff journeys. | A successful HTTP response alone does not prove the UI works. |
| Amp local runner | Run another coding-agent workflow on my laptop. | Included from my stated usage and the local runner installation; internal personalization mechanics are not asserted. |
| Direct web search | Research current documentation, markets, and alternatives. | My preferred default for web research. |
| Treg | Paid external-data and media capabilities when explicitly requested. | Optional; installed availability is not permission to incur costs. |
| 1Password tooling | Manage environment-secret workflows when needed. | No values or account configuration are exported here. |
| OpenAI developer documentation tools | Look up primary technical references when needed. | Available integration, not a mandatory step in every task. |
| Node REPL, DevCoach, Claudia | Additional integrations present in the local configuration. | Presence establishes configuration only, not regular coding use. |

The local configuration also has memory and multi-agent feature switches enabled. Multi-agent work has appeared in some larger project histories, but that does not make independent agents a default step for every change. Tool availability and task instructions determine what can run.

## Permissions

My collaboration preference distinguishes discussion, planning, implementation, and publication. Once implementation is authorized and clear, I prefer the agent to continue without repeatedly asking permission. A request to review does not authorize a push or deployment. Current explicit authorization takes precedence over a general default.

Sandbox and approval behavior varies by environment; no broad permission profile is included in this export.
