# How I use it day to day

## Understanding a codebase

I use the agent to trace a complete path through the code: where a request enters, who owns its state, what calls the model or integration, where the result is stored, and how it reaches the browser. I ask questions about responsibility and failure behavior before deciding to add another abstraction.

For larger projects, an architecture index helps the next session start from the current system. Historical plans explain intent; the source establishes what exists.

## Exploring a product idea

My use extends beyond implementation. I investigate the actual user, buyer, existing workaround, alternatives, and distribution path. The research skills push toward concrete workflows and disconfirming evidence. A generated concept, search-volume estimate, or simulated buyer review is a hypothesis input; it does not establish demand.

## Implementing a feature

I describe the outcome and relevant constraints, then let the agent carry a coherent implementation through. For a substantial product or architecture decision I may explicitly ask to discuss and plan first. Once the direction is agreed, I prefer progress over repeated permission questions.

The design should be understandable in the existing codebase. I challenge speculative machinery, duplicated paths, ambiguous responsibilities, and helpers that make a function shorter while hiding the workflow.

For larger food-delivery features, the project uses persistent worktrees with separate databases and ports. Smaller changes can remain in the current checkout. That isolation strategy is project-specific rather than a universal requirement.

## Reviewing code and tests

I use AI for review, and I also question the generated result myself. Recurring questions include:

- Does this name describe what the function does now or an outcome that happens later?
- Can I follow the state changes from top to bottom?
- Is the extra process, abstraction, or file needed for the actual requirement?
- Does this test belong at this boundary?
- Does its description match the guarantee its assertions establish?
- Does a helper hide the main action or make the setup misleading?

Those questions produced the detailed [style](../preferences/coding/style.md), [naming](../preferences/coding/naming.md), and [testing](../preferences/coding/testing.md) preferences exported here.

## Verifying a feature

I expect checks matched to the change. Many Phoenix repositories require `mix precommit`; some add their own verification command or worktree wrapper. Focused tests establish particular behaviors, while browser checks establish the interactions actually exercised.

For a multi-role workflow, I want a full journey with fictional accounts and isolated sessions, followed by a report of the observed result. I also want the limits: mocked SMS, a real provider call, persistence checked in a database, a local preview, and a production release are different evidence.

When an environment issue makes a result unreliable, fix the relevant setup and check the fix. For example, isolated code folders do not by themselves isolate databases, browser cookies, or development reload patterns.

## Releasing and handing off

Before release, inspect the intended diff and preserve unrelated work. Where committed-only deployment is requested, build from that revision. After deployment, inspect the affected live routes and behavior.

The report should say what changed, what passed, and what remains unresolved. A local commit, a remote push, and a deployment are separate events. I do not want an old successful check presented as proof of a later edit.

## Improving the setup

When I explicitly ask to save a preference, it goes in the appropriate topic file. A project-specific mistake belongs in that project's instructions or verification workflow. Reusable skills describe a method; project guides own their concrete commands and constraints.

This feedback loop is part of the setup: a useful correction should be available to the next session without creating duplicate, conflicting instruction lists.
