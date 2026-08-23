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
- Separate native support from import or copy-based workarounds.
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

- **Codex, Kimi Code CLI, and DeepSeek Harness:** Use `AGENTS.md` in the project root.
- **Qwen Code:** Its default rules file is `QWEN.md`. It can also read an existing `AGENTS.md`.
- **Claude Code:** It reads `CLAUDE.md` by default. It does not automatically read `AGENTS.md`. Create `CLAUDE.md` in the project root and add `@AGENTS.md` to reuse the same rules.
- **TRAE:** It supports `AGENTS.md` in the project root. When the agent mentions or reads files in a subdirectory, it also includes rule files in that directory, including `AGENTS.md`. You can still use `project_rules.md` and `user_rules.md` for TRAE-specific project and personal rules.

See the [project overview](../../README.md#how-agent-files-differ-across-ai-tools) for file names, layered loading behavior, and official sources.

## Add Project and Business Rules

The shared General rules guide the agent’s basic behavior. They should not contain business logic for one project. Keep business rules in a separate file and always link to it from the main project instructions. This prevents the agent from missing them in a new conversation when the user does not mention them again.

Copy this comment to the bottom of your project’s `AGENTS.md`. Replace the path, then remove the comment markers:

```md
<!-- Follow the additional rules in `business-rules.md`. -->
```
