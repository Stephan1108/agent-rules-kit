# Agent Default Rules: Coding

[&larr; Back to index](../../README.md) | English | [简体中文](../../zh-CN/Coding/README.md)

These are default collaboration rules for AI coding agents. Add the rules file to a project, and agents that support project instruction files can load it in every new conversation. You do not need to paste the same prompt each time.

The rules help prevent common issues:

- Starting implementation before requirements are clear
- Treating guesses as facts or business rules
- Expanding the scope without approval
- Ignoring existing configs, components, and engineering standards
- Adding unnecessary abstraction and complexity to simple work

## Core Principles

- Implement clear, safe requests directly. Propose materially unconfirmed decisions first.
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

- **Codex, Kimi Code CLI, and DeepSeek Harness:** Use `AGENTS.md` in the project root.
- **Qwen Code:** Its default rules file is `QWEN.md`. It can also read an existing `AGENTS.md`.
- **Claude Code:** It reads `CLAUDE.md` by default. It does not automatically read `AGENTS.md`. Create `CLAUDE.md` in the project root and add `@AGENTS.md` to reuse the same rules.
- **TRAE:** It supports `AGENTS.md` in the project root. When the agent mentions or reads files in a subdirectory, it also includes rule files in that directory, including `AGENTS.md`. You can still use `project_rules.md` and `user_rules.md` for TRAE-specific project and personal rules.

See the [project overview](../../README.md#how-agent-files-differ-across-ai-tools) for file names, layered loading behavior, and official sources.

## Add Business Rules

The shared Coding rules guide how the agent works. They should not contain business logic for one project. Keep business rules in a separate file and always link to it from the main project instructions. This helps the agent find those rules in a new conversation, even when the user does not mention them again.

Copy this comment to the bottom of your project’s `AGENTS.md`. Replace the path, then remove the comment markers:

```md
<!-- Follow the additional rules in `business-rules.md`. -->
```
