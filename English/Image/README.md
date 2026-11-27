# Agent Default Rules: Image

[&larr; Back to index](../../README.md) | English | [简体中文](../../zh-CN/Image/README.md)

These are default rules for AI image generation and editing. They cover text-to-image, reference-based generation, local edits, style changes, outpainting, background removal, and visual variants. Add the rules file to a project, and agents that support project instruction files can load it in every new conversation. This keeps visual goals and editing boundaries consistent.

The rules help prevent common issues:

- Editing or generating an image when the user only asked for analysis or advice
- Failing to separate new generation from a local edit
- Changing people, products, or brand details from a reference without approval
- Mixing conflicting style terms and losing the visual direction
- Changing approved parts while editing one detail
- Missing text accuracy, aspect ratio, target channel, or delivery specs

## Core Principles

- Without a clear request to act, analyze or propose only. When the user clearly requests generation or editing, proceed without unnecessary confirmation.
- Identify the task type and final use first.
- Follow the reference image and the user’s clear requirements.
- Use reasonable defaults for non-critical details; offer options when a material visual direction has no safe default.
- Clearly define composition, style, lighting, text, and constraints.
- Change only the requested variables in each round. Keep approved parts.
- Check text, brand elements, and generation issues before delivery.

These rules guide the agent’s default behavior. They do not replace direct instructions for the current task. If there is a conflict, system instructions, developer instructions, and direct user requests take priority.

Analysis, review, and prompt-writing requests do not authorize image generation or editing. A clear request to generate or edit an image provides authorization within its stated scope; ask only when a missing decision would materially change the result or risk.

## Real-World Usage Example

**User request**

> Change the background of this product photo to light gray. Keep everything else unchanged.

**How the agent should respond**

- Treat this as a local edit, not a full regeneration.
- Change only the background. Keep the product shape, proportions, layout, logo, and text unchanged.
- Preserve approved colors and visual details.
- Check edges, shadows, text, and brand elements before delivery.
- Call out any detail that could not be preserved exactly.

**What this avoids:** accidental product changes, altered brand assets, broken text, and unrelated layout or style changes.

## Download and Use

[View or download AGENTS.md](AGENTS.md)

Copy the file to the root of your image project:

```text
your-image-project/
├── AGENTS.md
├── references/
├── prompts/
└── outputs/
```

For agents that support layered instructions, you can add more specific rules in a subdirectory:

```text
your-image-project/
├── AGENTS.md                  # Default rules for the whole image project
└── campaigns/
    └── spring-launch/
        └── AGENTS.md          # Visual and delivery rules for this campaign
```

Subdirectory rules should include only what is unique to that project, brand, or campaign. Do not repeat parent rules or create conflicts.

## Use With Different Agents

- **Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Kimi Code CLI, and DeepSeek Harness:** Place `AGENTS.md` directly in the project root (and subdirectories when needed).
- **Qwen Code:** Defaults to `QWEN.md` and also reads `AGENTS.md`.
- **Gemini CLI:** Defaults to `GEMINI.md`; set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `.gemini/settings.json` to reuse `AGENTS.md`.
- **Claude Code:** Reads `CLAUDE.md` by default; create `CLAUDE.md` in the project root with `@AGENTS.md` to import the shared rules.
- **TRAE:** Supports `AGENTS.md` in the project root and loads subdirectory rule files on demand alongside `project_rules.md` and `user_rules.md`.

See the [Agent Tool Compatibility table](../../README.md#agent-tool-compatibility) for file names, layered loading behavior, and official sources.

## Add Brand and Visual Rules

The shared Image rules guide how the agent generates and edits images and should not embed standards for a single brand or campaign. Keep logo usage, brand colors, restrictions, fonts, product details, and channel specs in separate files and link to them at the bottom of your project’s `AGENTS.md`:

```md
## Project Context

- **Brand & visual guidelines:** Follow `docs/brand-image-rules.md` for palette, typography, and logo rules.
- **Delivery specs:** Check `docs/channel-specs.md` for aspect ratios, safe areas, and export formats.
```
