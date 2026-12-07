# My AI development workflow

**Codex and Amp, persistent context, custom skills, and daily workflows that turn conversations into useful work.**

I'm [Uzair Aslam](https://github.com/uzairaslam196), a software engineer and product builder. This is a public snapshot of how I use AI across my projects: understanding unfamiliar code, exploring product ideas, implementing features, debugging, reviewing changes, and checking user journeys.

## The short answer

> My default coding agent is Codex, and I also use Amp with a local runner. I keep persistent engineering preferences and reusable skills for research, building, review, and verification. I use agents for implementation and recurring work: a daily knowledge workflow reviews accessible chat histories, maintains useful notes, and connects ideas in a Mac app the agent built for me. I also schedule people, small-business, and job-opportunity discovery. I guide the product and engineering decisions, inspect the changes, and check the resulting behavior. The setup becomes more useful as its context accumulates.

## What my setup looks like

| Layer | What I use it for |
| --- | --- |
| **Codex desktop + terminal** | Work in the actual repository, inspect code and history, implement changes, run commands, and keep project context together. |
| **Amp + local runner** | Another coding setup I use and am finding increasingly personalized over time. |
| **Preferences + `AGENTS.md`** | Tell the agent how I want to collaborate and what readable code and meaningful tests look like. |
| **Custom skills** | Give research, implementation, review, and verification different workflows and acceptance criteria. |
| **Browser / computer use** | Inspect responsive layouts and walk through the product's real interactions. |
| **Git, GitHub, and worktrees** | Inspect diffs, preserve unrelated work, isolate larger features, and review contributions. |
| **Project notes + memory** | Retain decisions and unresolved gaps, then recheck current code before relying on historical results. |
| **Daily knowledge curation** | Turn useful information from accessible chat histories into maintained notes and connections in my local knowledge base. |
| **Scheduled discovery** | Find relevant people, explore small businesses, and surface job opportunities for review. |

Model choice changes with the task and available environment. My local configuration is recorded in [the setup snapshot](docs/setup.md); a configured default does not identify the model used for every chat.

## A concrete example: my knowledge app

My `my_docs` project has a daily knowledge-curation workflow that incrementally reviews accessible conversation histories on my laptop, extracts useful decisions and ideas, and improves existing notes. The agent also built **Knowledge Observatory**, a Mac app where I can search and read those notes, explore how ideas from different conversations connect, and open related documents side by side.

The workflow tracks what it has reviewed and what remains unseen. The app makes that accumulated context useful to me, beyond the original chat. [See the knowledge workflow and scheduled-discovery example](examples/knowledge-and-schedules.md).

## A normal task

1. **Understand the outcome.** Define the user journey, constraints, and what would count as done. For product ideas, investigate the user and workflow first.
2. **Load context.** Read the relevant preferences, project instructions, architecture map, and current code. Check the working tree.
3. **Choose a small design.** Make ownership, state changes, expected failures, and external effects explicit.
4. **Build and inspect.** Let the agent implement a coherent change. Question confusing names, unnecessary abstractions, and tests that obscure the behavior.
5. **Verify the behavior.** Run focused checks, the project's required checks, and a browser journey where relevant. Record the source and limitations.
6. **Ship within the agreed scope.** Distinguish a local edit, commit, push, and deployment. Preserve unrelated changes.
7. **Improve the next run.** Save an explicit preference or fix a recurring environment problem when appropriate.

```mermaid
flowchart LR
    Outcome[User outcome] --> Context[Preferences and project context]
    Context --> Design[Small design]
    Design --> Build[Implementation]
    Build --> Review[Code and behavior review]
    Review --> Verify[Tests and user journey]
    Verify --> Ship[Scoped release]
    Verify -->|Finding| Build
    Ship --> Learn[Instructions and evidence]
    Learn --> Context
```

## Where I stay involved

- **Product decisions:** who the feature serves, how the workflow should feel, and what should happen when something goes wrong.
- **Code quality:** explicit state transitions, readable pipelines, focused responsibilities, and names that describe the action.
- **Test meaning:** what a test actually proves, which boundary owns it, and whether artificial timing is explained.
- **Release judgment:** what was checked, what remains mocked or untested, and which changes are being published.

For example, I questioned `respond(server, message_id)` in a streaming chat because it started generation for saved input. `process_pending_message(server, message_id)` made the action clearer. I also asked to split a reconnection test that mixed in stale-event filtering. Those corrections became reusable [naming](preferences/coding/naming.md) and [testing](preferences/coding/testing.md) guidance.

## Explore the repository

| Start here | Contents |
| --- | --- |
| [Setup](docs/setup.md) | Agent, model snapshot, stack, tools, context, and optional capabilities. |
| [Day-to-day workflow](docs/day-to-day.md) | How I use AI from investigation through release. |
| [Preferences](preferences/README.md) | Public export of my actual collaboration, style, design, naming, and testing preferences. |
| [Skills](skills/README.md) | Ten custom skills and how I choose between them. |
| [Worked examples](examples/README.md) | Concrete corrections, verification practices, a scoped release, and a public contribution. |
| [Knowledge app and schedules](examples/knowledge-and-schedules.md) | Daily chat-to-notes curation, the Mac app, and recurring discovery work. |
| [Prompt examples](examples/prompts.md) | Reusable requests based on recurring work. |
| [Using this setup](docs/adapting-the-setup.md) | Adopt selected preferences and skills without replacing your own configuration. |
| [Sources and limits](docs/sources-and-limits.md) | How this snapshot was assembled and what it establishes. |

**Public code example:** [ZAQ PR #958 — workflow context windows](https://github.com/www-zaq-ai/zaq/pull/958), authored from my account and merged on 24 November 2026. Private project examples here are summaries, with their verification limits stated.

**Snapshot:** 7 December 2026. This repository was assembled with Codex from my existing setup, preferences, selected project files, and conversation history. It is a curated public export; my private preference tree remains the source I maintain for daily use. Third-party plugin packages, credentials, private transcripts, and employer code are excluded.
