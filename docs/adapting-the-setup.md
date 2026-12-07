# Adopting selected parts

This is a public snapshot of my setup. Read and select the parts that fit your work; the repository does not install anything automatically.

## Preferences

Start with [the index](../preferences/README.md). Copy selected topics into your own instruction location and use a short entry point to route the agent to them. Adjust examples and stack assumptions to your codebase.

The public preferences use repository-relative links. My private setup uses its own local preference tree. Changes to this repository do not synchronize that private tree.

For a project-local version, the structure can be:

```text
your-project/
  AGENTS.md
  docs/agent-preferences/
    README.md
    collaboration.md
    style.md
    design.md
    naming.md
    testing.md
```

Have `AGENTS.md` point to the index. Keep project commands, architecture, and domain requirements in the project rather than turning them into global rules.

## Skills

Choose a skill from [the catalog](../skills/README.md) and inspect its `SKILL.md`. The portable skills in this export use ordinary Markdown instructions. The target-user-research skill also has a `references/` directory; keep that directory with it.

For a project-local skill, copy the complete selected directory into the project's `.agents/skills/` directory using your environment's skill support. For example:

```text
your-project/.agents/skills/
  builder/SKILL.md
  reviewer/SKILL.md
  verifier/SKILL.md
```

Copying files does not grant tool access, configure an integration, or prove the agent loaded the skill. Check what your agent actually exposes. I do not treat a list of installed tools as evidence that I use every one daily.

## Configuration

The [configuration example](../config/codex.example.toml) contains three allowlisted values from my dated local setup. It is not a complete configuration or an installer. Keep your existing providers, credentials, permission settings, and project entries private. Select a model supported in your environment.

## Verification

Start with the repository's existing checks and one meaningful user journey. Add environment isolation or richer evidence only when the workflow needs it. The food-delivery example explains why its extra safeguards exist; it is not a prescription to build the same harness for every project.
