# Agent Default Rules: Coding

[&larr; Back to index](../../README.md) | English | [简体中文](../../zh-CN/Coding/README.md)

These are default collaboration rules for AI coding agents. Add the rules file to a project, and agents that support project instruction files can load it in every new conversation. You do not need to paste the same prompt each time.

The rules help prevent common issues:

- Editing code when the user only asked for a code review, explanation, or root-cause analysis
- Starting implementation before requirements are clear
- Treating guesses as facts or business rules
- Expanding the scope without approval
- Ignoring existing configs, components, and engineering standards
- Adding unnecessary abstraction and complexity to simple work

## Core Principles

- Answer review, debugging analysis, and architecture questions without editing files; implement clear, safe requests directly and propose materially unconfirmed decisions first.
- Prefer configuration and reuse existing solutions.
- Separate facts from assumptions. Do not invent business rules.
- Change only what the current task needs.
- Keep the solution simple and testable. Avoid over-engineering.
- Verify the result before claiming completion.
- Preserve existing user changes and protect sensitive data.

These rules guide the agent’s default behavior. They do not replace direct instructions for the current task. If there is a conflict, system instructions, developer instructions, and direct user requests take priority.

## Real-World Usage Example

**User request**

> Fix the submit button so users cannot submit the form twice.

**How the agent should respond**

- Trace the current submission flow and find why the request fires twice.
- Make the smallest change that prevents duplicate submissions.
- Reuse the existing request, state, and component patterns.
- Leave unrelated and uncommitted changes alone.
- Run a focused test or verify the behavior before marking the task done.
- List larger refactoring ideas separately. Do not implement them without approval.

**What this avoids:** rewriting the submission flow, adding speculative abstractions, making unrelated changes, or marking the task done without verification.

## Download and Use

[View or download AGENTS.md](AGENTS.md)

Copy the file to the root of your code repository:

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

For agents that support layered instructions, you can add more specific rules in a subdirectory:

```text
your-project/
├── AGENTS.md              # Default rules for the whole project
└── src/
    └── billing/
        └── AGENTS.md      # Extra rules for the billing tree only
```

Subdirectory rules should include only what is unique to that directory. Do not repeat parent rules or create conflicts.

## Use With Different Coding Agents

- **Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Kimi Code CLI, and DeepSeek Harness:** Place `AGENTS.md` directly in the project root (and subdirectories when needed).
- **Qwen Code:** Defaults to `QWEN.md` and also reads `AGENTS.md`.
- **Gemini CLI:** Defaults to `GEMINI.md`; set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `.gemini/settings.json` to reuse `AGENTS.md`.
- **Claude Code:** Reads `CLAUDE.md` by default; create `CLAUDE.md` in the project root with `@AGENTS.md` to import the shared rules.
- **TRAE:** Supports `AGENTS.md` in the project root and loads subdirectory rule files on demand alongside `project_rules.md` and `user_rules.md`.

See the [Agent Tool Compatibility table](../../README.md#agent-tool-compatibility) for file names, layered loading behavior, and official sources.

## Add Commands and Business Rules

The shared Coding rules guide how the agent works, while verification commands and domain rules belong to each repository. Append a short section to the bottom of your project’s `AGENTS.md` with your real commands and doc paths:

```md
## Project Context

- **Verification commands:** Run `pnpm test`, `pnpm lint`, and `pnpm typecheck` before claiming completion.
- **Architecture & domain rules:** Read `docs/architecture.md` and `docs/business-rules.md` before changing core logic.
```
