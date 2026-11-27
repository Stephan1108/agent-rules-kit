# Agent Default Rules: General

[&larr; Back to index](../../README.md) | English | [简体中文](../../zh-CN/General/README.md)

These are default collaboration rules for general AI agent tasks. They cover analysis, research, writing, organizing information, planning, advice, and everyday assistant work. Add the rules file to a project, and agents that support project instruction files can load it in every new conversation. You do not need to repeat the same working boundaries.

The rules help prevent common issues:

- Editing, generating, or changing external systems when the user only asked for analysis or advice
- Starting before understanding the real goal
- Treating guesses, old information, or weak sources as facts
- Expanding the task or changing external systems without approval
- Ignoring the user’s terms, format, and existing standards
- Giving a long answer without a clear conclusion or completion status

## Core Principles

- Without a clear request to act, analyze or propose only. When the request is clear and safe, act without unnecessary confirmation.
- Identify the goal, deliverable, and definition of done first.
- Separate facts, inferences, and recommendations.
- Verify time-sensitive information first.
- Keep a tight scope and respect limits on external actions.
- Follow the existing context and writing style.
- Lead with the answer. Make the output clear and ready to use.

These rules guide the agent’s default behavior. They do not replace direct instructions for the current task. If there is a conflict, system instructions, developer instructions, and direct user requests take priority.

Analysis or planning requests do not authorize edits or external actions. A clear request to create or modify something provides authorization within its stated scope; destructive, irreversible, high-risk, or materially ambiguous external actions still require confirmation of the target and impact.

## Real-World Usage Example

**User request**

> Check whether Codex, Claude Code, and Cursor currently support `AGENTS.md`, and provide official sources.

**How the agent should respond**

- Check the latest official docs instead of relying on memory.
- Separate native support from import or config-based workarounds.
- Cite each factual claim and include the date checked when useful.
- Clearly call out anything that could not be verified.
- Return the comparison only. Do not edit files or change external systems.

**What this avoids:** stale product information, unsupported compatibility claims, weak sources, and unnecessary actions during a research-only task.

## Download and Use

[View or download AGENTS.md](AGENTS.md)

Copy the file to the root of your project:

```text
your-project/
├── AGENTS.md
├── docs/
└── resources/
```

For agents that support layered instructions, you can add more specific rules in a subdirectory:

```text
your-project/
├── AGENTS.md                  # General defaults for the whole project
└── research/
    └── AGENTS.md              # Extra rules for research tasks only
```

Subdirectory rules should include only what is unique to that directory. Do not repeat parent rules or create conflicts.

## Use With Different Agents

- **Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Kimi Code CLI, and DeepSeek Harness:** Place `AGENTS.md` directly in the project root (and subdirectories when needed).
- **Qwen Code:** Defaults to `QWEN.md` and also reads `AGENTS.md`.
- **Gemini CLI:** Defaults to `GEMINI.md`; set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `.gemini/settings.json` to reuse `AGENTS.md`.
- **Claude Code:** Reads `CLAUDE.md` by default; create `CLAUDE.md` in the project root with `@AGENTS.md` to import the shared rules.
- **TRAE:** Supports `AGENTS.md` in the project root and loads subdirectory rule files on demand alongside `project_rules.md` and `user_rules.md`.

See the [Agent Tool Compatibility table](../../README.md#agent-tool-compatibility) for file names, layered loading behavior, and official sources.

## Add Project and Business Rules

The shared General rules guide the agent’s baseline behavior and should stay free of project-specific domain logic. Store terminology, templates, and business rules in separate docs and reference them in a short section at the bottom of your project’s `AGENTS.md`:

```md
## Project Context

- **Terminology & style:** Follow `docs/style-guide.md`.
- **Domain rules:** Read `docs/business-rules.md` before drafting external deliverables.
```
