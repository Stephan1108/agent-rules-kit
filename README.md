# Agent Default Rules

<a><img alt="English (current language)" src="https://img.shields.io/badge/English-grey"></a> [![切换到简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-blue)](zh-CN/README.md) [![License: MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE) [![Templates: 4](https://img.shields.io/badge/Templates-4-blue)](#rule-types) [![Download ZIP](https://img.shields.io/badge/Download-ZIP-brightgreen?logo=github)](https://github.com/Stephan1108/agent-rules-kit/archive/refs/heads/main.zip)

Reusable, bilingual `AGENTS.md` templates for coding, research, image generation, and product design.

Add one rules file to your project to give AI agents consistent working boundaries, project context, and completion standards in every conversation. The templates are designed to reduce repeated prompts, missed constraints, and unnecessary rework.

![Agent Default Rules](Resource/cover.png)

## Quick Start

1. Choose the rules file that matches your task:

   - **General** · [View template](English/General/AGENTS.md) · [Raw file](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/English/General/AGENTS.md)
   - **Coding** · [View template](English/Coding/AGENTS.md) · [Raw file](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/English/Coding/AGENTS.md)
   - **Image** · [View template](English/Image/AGENTS.md) · [Raw file](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/English/Image/AGENTS.md)
   - **Product Design** · [View template](English/Product-Design/AGENTS.md) · [Raw file](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/English/Product-Design/AGENTS.md)

2. Place the chosen file in the root of your project as `AGENTS.md`:

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

Download a template directly without cloning (replace `Coding` with `General`, `Image`, or `Product-Design`):

```bash
curl -fsSL https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/English/Coding/AGENTS.md -o AGENTS.md
```

Or copy from a local clone:

```bash
cp English/Coding/AGENTS.md /path/to/your-project/AGENTS.md
```

3. Customize it with your project-specific verification commands, architecture notes, business rules, and constraints. Keep shared defaults concise, and link to detailed project documentation instead of copying it into the rules file.

> `AGENTS.md` files are persistent project instructions, not task-specific Agent Skills. Agent Skills use `SKILL.md` and are better suited to repeatable workflows with their own procedures and resources.

## Rule Types

This repository maintains four rule sets by task domain:

| Type | Use Cases | Docs |
| --- | --- | --- |
| General | General analysis, research, writing, and everyday agent tasks | [View General docs](English/General/README.md) |
| Coding | Software development, code review, debugging, testing, and refactoring | [View Coding docs](English/Coding/README.md) |
| Image | Image generation, image editing, and visual asset creation | [View Image docs](English/Image/README.md) |
| Product Design | Product design, UI design, interaction design, and design reviews | [View Product Design docs](English/Product-Design/README.md) |

### Combining Rule Sets

Full-stack or frontend projects often span both code and UI design. Avoid pasting two complete templates into a single file, which duplicates shared boundaries. Instead, put one primary template at the repository root and place only domain-specific rules in subdirectories:

```text
your-project/
├── AGENTS.md               # Primary Coding rules for the repository
└── src/
    └── ui/
        └── AGENTS.md       # UI states, tokens, and accessibility rules from Product Design
```

## Design Goals

- **Active by default:** Put stable rules in the agent file so every new conversation loads them.
- **Single source of truth:** Keep shared rules in one place.
- **Layered rules:** Store project-wide rules at the root. Add only directory-specific rules in subdirectories.
- **Clear boundaries:** Default rules guide the agent, but they do not override direct system, developer, or user instructions.
- **Focused context:** Keep rules short. Store detailed business knowledge in separate docs and link to them from the main rules file.

## Cross-Agent Setup

If your team uses multiple agent tools, keep `AGENTS.md` as the shared source of truth:

```text
your-project/
├── AGENTS.md      # Shared project rules
├── CLAUDE.md      # Imports AGENTS.md for Claude Code
├── src/
└── tests/
```

For tools that natively read `AGENTS.md`, place the file in the project root. Tools that default to a different entry file can import or configure `AGENTS.md` instead of duplicating it. For example, in `CLAUDE.md`:

```md
<!-- CLAUDE.md -->
@AGENTS.md

## Claude Code-Specific Rules

- Add tool-specific instructions only when needed.
```

Automatic loading of `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `QWEN.md` is a feature of the **agent tool or runtime**. The base model API does not scan the file system by itself. When using a model through an IDE or CLI agent, follow that tool’s loading rules.

If a tool requires a separate rules file and cannot import or configure `AGENTS.md`, generate or sync it from the shared source rather than maintaining multiple copies by hand.

## Agent Tool Compatibility

This table is based on official docs and repositories verified through November 2026. Products may update their file names, loading scope, or precedence over time; check the linked official sources for the latest details.

| Product / Agent | Default or Supported Rule Files | Subdirectory Rules | Key Differences and Official Sources |
| --- | --- | --- | --- |
| Codex | `AGENTS.md`, `AGENTS.override.md` | Yes | Aggregates instructions from the project root down to the current working directory, with deeper files taking precedence; `AGENTS.override.md` overrides standard instructions in the same directory. See [OpenAI: Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) and [AGENTS.md](https://agents.md/). |
| Claude Code | `CLAUDE.md`, `CLAUDE.local.md` | Yes | Loads `CLAUDE.md` from parent directories down to the working directory and loads deeper subdirectories on demand. Reads `CLAUDE.md` rather than `AGENTS.md` directly, and supports importing `@AGENTS.md`. See [Claude Code Memory docs](https://code.claude.com/docs/en/memory). |
| Cursor | `AGENTS.md`, `.cursor/rules/*.mdc` | Yes | Natively reads plain-Markdown `AGENTS.md` in the root and subdirectories, scoping nested files to their subtree with deeper files taking precedence. Use `.cursor/rules/*.mdc` when glob matching or conditional frontmatter triggers are needed. See [Cursor Rules docs](https://docs.cursor.com/context/rules). |
| GitHub Copilot | `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` | Yes | Supports root and nested `AGENTS.md` across Copilot coding agent, CLI, IDE chat, and code review alongside `.github/copilot-instructions.md`, applying the nearest `AGENTS.md` for files in scope. See [GitHub Copilot custom instructions docs](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot). |
| Google Antigravity | `AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md` | Yes | Discovers `AGENTS.md` and `GEMINI.md` hierarchically from the current working directory up to the repository root, alongside workspace rules in `.agents/rules/`. See [Antigravity Rules docs](https://antigravity.google/docs/rules). |
| Gemini CLI | `GEMINI.md`; supports `AGENTS.md` via settings | Yes | Loads `GEMINI.md` hierarchically from `~/.gemini/GEMINI.md`, the project root, and subdirectories. Set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `.gemini/settings.json` to read `AGENTS.md` directly. See [Gemini CLI repository](https://github.com/google-gemini/gemini-cli). |
| OpenCode | `AGENTS.md`, fallback to `CLAUDE.md` | Yes | Loads global `~/.config/opencode/AGENTS.md` and project `AGENTS.md` hierarchically, falls back to `CLAUDE.md` when `AGENTS.md` is absent, and accepts extra instruction paths in `opencode.json`. See [OpenCode Rules docs](https://opencode.ai/docs/rules/). |
| Qwen Code | `QWEN.md`, compatible with `AGENTS.md` | Yes | Merges hierarchical instructional context from general to specific, where more specific rules supplement or override broad rules. Repositories with `AGENTS.md` do not need a duplicate file. See [Qwen Code: Memory](https://qwenlm.github.io/qwen-code-docs/en/users/features/memory/) and [Hierarchical Context Files](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/#context-files-hierarchical-instructional-context). |
| Kimi Code CLI | `AGENTS.md`, including Kimi-specific locations | Yes | Loads `AGENTS.md` hierarchically from the Git project root to the current working directory, giving deeper rules higher priority. See [Kimi Code docs](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html) and [kimi-cli changelog](https://github.com/MoonshotAI/kimi-cli/blob/main/CHANGELOG.md). |
| DeepSeek Harness | `AGENTS.md`, `CLAUDE.md`, plus `.local.md` overrides | Yes | Loads user-level `$DSH_HOME/AGENTS.md` first, then project files from root to the working directory, with more specific instructions taking priority. See [DeepSeek Harness docs](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/context/agent-instructions/README.md). |
| TRAE / Doubao coding tools | `AGENTS.md`, `project_rules.md`, `user_rules.md` | Yes, on demand | Supports root `AGENTS.md` and includes subdirectory rule files when reading files in that directory, alongside TRAE’s native Rules (`user_rules.md` > `project_rules.md`). See [TRAE changelog](https://www.trae.ai/changelog) and [TRAE Rules guide](https://www.trae.ai/blog/trae_tutorial_0825?v=1). |
| DeepSeek API / DeepSeek models | No standard project rules file | Not applicable | The model API does not scan project directories. When DeepSeek powers Claude Code, GitHub Copilot, OpenCode, or another harness, that agent tool loads the project rules. See [DeepSeek agent integration docs](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code). |
| Doubao models | No standard project rules file | Not applicable | Official Doubao model API docs do not scan `AGENTS.md` automatically. When using Doubao through an IDE or agent framework, follow that tool’s rule loading mechanism. |
