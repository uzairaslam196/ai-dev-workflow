# From daily conversations to a knowledge app

One of my most useful examples is **`my_docs`**: a maintained knowledge base built from ideas, decisions, and lessons that come up while I work with agents.

## The daily workflow

I discuss projects and ideas across many chats. A daily curator incrementally reviews accessible histories, including local conversation records on my laptop, and extracts information worth keeping. It can also review explicitly configured connected sources. It turns that material into useful notes, updates existing documents, and connects related ideas.

The aim is cumulative usefulness. A recurring technical lesson can become a playbook; related product discussions can become a clearer opportunity brief; a decision can retain its rationale and next step. The instructions prefer improving an existing artifact and allow no content edit when there is no worthwhile improvement.

The workflow retains review checkpoints and a coverage ledger so it can resume rather than reread everything. It separates facts, inferences, hypotheses, and decisions, and keeps source references with the knowledge it promotes. Connections are labeled by their evidence rather than treated as certain simply because a graph displays them.

```mermaid
flowchart LR
    Chats[Accessible conversation histories] --> Review[Incremental review]
    Review --> Notes[Maintained Markdown notes]
    Review --> State[Review checkpoints and backlog]
    State --> Review
    Notes --> Index[Search and relationship index]
    Index --> App[Knowledge Observatory on Mac]
    App --> Reading[Read notes and explore connected ideas]
```

## The Mac app the agent built

The agent built and installed **Knowledge Observatory** for this knowledge base. Its three views give the notes different uses:

| View | What I can do |
| --- | --- |
| **Workbench** | See the current focus, decisions, next action, and recently updated documents. |
| **Library** | Search and filter notes and read Markdown in the app. |
| **Connections** | Explore document stars grouped into constellations, inspect relationships, and follow a thread across ideas. |

I can open related documents side by side, scroll them independently, swap the source document, and see a connection's type and confidence. The map supports zooming, panning, and contextual labels.

Markdown files remain the source of truth. A build generates the searchable index and relationship data. The Mac app can read that generated index with the local web server and Codex closed; the scheduled curator is a separate process with its own runtime requirements.

This gives me a practical way to return to ideas from day-to-day agent conversations, understand their connections, and decide what to work on next.

## Other scheduled work

I also use recurring schedules to find relevant people, explore small businesses, and identify job opportunities. These are part of how I use agents day to day, alongside coding.

| Routine | Intended value |
| --- | --- |
| **Knowledge curation** | Keep useful context organized and connected as conversations accumulate. |
| **People discovery** | Surface potentially relevant collaborators, partners, or contacts for review. |
| **Small-business exploration** | Find qualified businesses and investigate concrete workflows or service opportunities. |
| **Job-opportunity discovery** | Surface relevant roles and opportunities for a decision about next steps. |

My inspected Codex manifests confirm active daily knowledge curation and recurring small-business discovery. The business schedule currently runs more frequently than daily. People and job-opportunity routines are included from my own description of my setup; their exact configurations and execution results were not audited for this export.

Research, a qualified lead, a draft, an actual message, a reply, and a successful outcome are separate stages. This public example contains no contact lists, private notes, mailbox details, or outreach instructions.

## What was checked for this write-up

The project README, curator instructions, current review state, selected project history, and installed app presence were inspected on **7 December 2026**. They support the workflow and interface described here. The app was not rebuilt or browser-tested again for this documentation update.

The curator's baseline review is still in progress. The workflow is designed to work across my accessible chats, but I do not claim every conversation has already been fully reviewed. Missing source access and remaining backlog stay visible rather than being counted as completed work.

Running on my laptop does not imply every model request or connected-source review is offline. The local viewer and Markdown files are distinct from the services used during curation.
