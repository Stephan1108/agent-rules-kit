# Agent Default Rules: Product Design

[&larr; Back to index](../../README.md) | English | [简体中文](../../zh-CN/Product-Design/README.md)

These are default collaboration rules for AI product design agents. They cover product flows, information architecture, screens, components, interactions, and design reviews. Add the rules file to a project, and agents that support project instruction files can load it in every new conversation. This helps them follow product boundaries and the existing design system.

The rules help prevent common issues:

- Editing or generating a design when the user only asked for analysis or a review
- Drawing a UI before understanding user goals and business flows
- Inventing permissions, states, fields, or product logic
- Ignoring the design system and rebuilding existing components
- Designing only the ideal state and missing errors or edge cases
- Redesigning the whole product or visual system for a local request
- Creating a design that looks good but cannot be built, accessed, or tested

## Core Principles

- Without a clear request to act, analyze or propose only. When the user clearly requests design or implementation, proceed without unnecessary confirmation.
- Start with user goals, business goals, and the use case.
- Separate known requirements, design assumptions, and design recommendations.
- Reuse existing components, variables, and design tokens first.
- Confirm the information structure and flow before visual details.
- Cover required states, responsive behavior, and accessibility.
- Keep the design scoped. Make the delivery buildable and testable.

These rules guide the agent’s default behavior. They do not replace direct instructions for the current task. If there is a conflict, system instructions, developer instructions, and direct user requests take priority.

Analysis, research, and review requests do not authorize design changes. A clear request to create, update, or implement a design provides authorization within its stated scope; ask only when missing information would materially change the product flow, scope, effort, or risk.

## Real-World Usage Example

**User request**

> Add a member-management page to the admin dashboard.

**How the agent should respond**

- Identify the target users, core tasks, existing roles, and permission model before defining the flow.
- Separate confirmed requirements from design assumptions. Do not invent roles or access rules.
- Reuse the existing table, filters, buttons, form controls, variables, and design tokens.
- Include the states this feature needs: loading, empty, error, success, and insufficient permissions.
- Document responsive behavior and key interactions so the design is ready for implementation and QA.
- Keep unrelated admin pages and the broader visual system out of scope.

**What this avoids:** invented permissions, duplicate components, happy-path-only designs, scope creep, and handoffs that engineering cannot implement reliably.

## Download and Use

[View or download AGENTS.md](AGENTS.md)

Copy the file to the root of your product design project:

```text
your-product-project/
├── AGENTS.md
├── product/
├── design-system/
└── screens/
```

For agents that support layered instructions, you can add more specific rules in a subdirectory:

```text
your-product-project/
├── AGENTS.md                      # Default design rules for the whole product
└── features/
    └── checkout/
        └── AGENTS.md              # Business and design rules for checkout only
```

Subdirectory rules should include only what is unique to that feature, platform, or flow. Do not repeat parent rules or create conflicts.

## Use With Different Agents

- **Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Kimi Code CLI, and DeepSeek Harness:** Place `AGENTS.md` directly in the project root (and subdirectories when needed).
- **Qwen Code:** Defaults to `QWEN.md` and also reads `AGENTS.md`.
- **Gemini CLI:** Defaults to `GEMINI.md`; set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `.gemini/settings.json` to reuse `AGENTS.md`.
- **Claude Code:** Reads `CLAUDE.md` by default; create `CLAUDE.md` in the project root with `@AGENTS.md` to import the shared rules.
- **TRAE:** Supports `AGENTS.md` in the project root and loads subdirectory rule files on demand alongside `project_rules.md` and `user_rules.md`.

See the [Agent Tool Compatibility table](../../README.md#agent-tool-compatibility) for file names, layered loading behavior, and official sources.

## Add Product and Design System Rules

The shared Product Design rules guide the design process and should stay independent of a single product’s domain logic or tokens. Keep role permissions, state flows, component standards, design tokens, copy rules, and platform constraints in separate docs and reference them at the bottom of your project’s `AGENTS.md`:

```md
## Project Context

- **Design system & tokens:** Reuse components and tokens defined in `docs/design-system.md`.
- **Product & role rules:** Check `docs/product-design-rules.md` for permissions, state flows, and copy standards.
```
