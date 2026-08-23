# Agent Default Rules

English | [简体中文](zh-CN/README.md)

Reusable, bilingual `AGENTS.md` templates for coding, research, image generation, and product design.

Add one rules file to your project to give AI agents consistent working boundaries, project context, and completion standards in every conversation. The templates are designed to reduce repeated prompts, missed constraints, and unnecessary rework.

![Agent Default Rules](Resource/cover.png)

## Quick Start

1. Choose the rules file that matches your task:

   - [General AGENTS.md](English/General/AGENTS.md)
   - [Coding AGENTS.md](English/Coding/AGENTS.md)
   - [Image AGENTS.md](English/Image/AGENTS.md)
   - [Product Design AGENTS.md](English/Product-Design/AGENTS.md)

2. Download the file and place it in the root of your project as `AGENTS.md`:

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

If you cloned this repository, you can copy a template from the command line. For example:

```bash
cp English/Coding/AGENTS.md /path/to/your-project/AGENTS.md
```

3. Customize it with your project-specific commands, architecture, business rules, and constraints. Keep shared defaults concise, and link to detailed project documentation instead of copying it into the rules file.

> `AGENTS.md` files are persistent project instructions, not task-specific Agent Skills. Agent Skills use `SKILL.md` and are better suited to repeatable workflows with their own procedures and resources.

## Rule type

This project includes four rule sets for different tasks:

| type | Use Cases | Docs |
| --- | --- | --- |
| General | General analysis, research, writing, and everyday agent tasks | [View General docs](English/General/README.md) |
| Coding | Software development, code review, debugging, testing, and refactoring | [View Coding docs](English/Coding/README.md) |
| Image | Image generation, image editing, and visual asset creation | [View Image docs](English/Image/README.md) |
| Product Design | Product design, UI design, interaction design, and design reviews | [View Product Design docs](English/Product-Design/README.md) |

Choose the General, Coding, Image, or Product Design rules based on your project or task.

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
├── CLAUDE.md      # Imports AGENTS.md
├── src/
└── tests/
```

For tools that support `AGENTS.md`, place the file in the project root. Tools that use a different entry file can point to the same rules. For example:

```md
<!-- CLAUDE.md -->
@AGENTS.md

## Claude Code-Specific Rules

- Add tool-specific instructions only when needed.
```

Automatic loading of `AGENTS.md`, `CLAUDE.md`, and `QWEN.md` is a feature of the **agent tool or runtime**. The base model API does not scan the file system by itself. If you use the same model with a different agent tool, follow that tool’s loading rules.

If a tool requires a separate rules file and cannot import another file, generate or sync it from the shared source. Avoid maintaining several copies by hand because they can drift over time.

## Agent Tool Compatibility

This table is based on official docs or repositories available on August 23, 2026. Products may change their file names, loading scope, or priority. Use the links below to check the latest details.

| Product / Agent | Default or Supported Rule Files | Subdirectory Rules | Key Differences and Official Sources |
| --- | --- | --- | --- |
| Codex | `AGENTS.md`, `AGENTS.override.md` | Yes | Codex combines instructions from the project root to the current working directory. More specific files come later. In the same directory, `AGENTS.override.md` can override standard project instructions. See [OpenAI: Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/). |
| Claude Code | `CLAUDE.md`, `CLAUDE.local.md` | Yes | Claude Code loads files from parent directories down to the current working directory. It adds files from deeper directories when it reads those directories. It reads `CLAUDE.md`, not `AGENTS.md`, but `CLAUDE.md` can import `AGENTS.md` with `@AGENTS.md`. See the [Claude Code docs](https://code.claude.com/docs/en/memory). |
| Qwen Code | `QWEN.md`, with support for `AGENTS.md` | Yes | Qwen calls this “hierarchical instructional context.” It merges content from general to specific. More specific rules usually add to or override broad rules. Repositories with `AGENTS.md` do not need a second copy. See [Qwen Code: Memory](https://qwenlm.github.io/qwen-code-docs/en/users/features/memory/) and [Hierarchical Context Files](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/#context-files-hierarchical-instructional-context). |
| Kimi Code CLI | `AGENTS.md`, including `AGENTS.md` in Kimi-specific locations | Yes | Kimi supports layered loading from the Git project root to the current working directory. It loads each `AGENTS.md` along the path. Deeper rules have higher priority. See the [Kimi Code docs](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html) and [official changelog](https://github.com/MoonshotAI/kimi-cli/blob/main/CHANGELOG.md). |
| DeepSeek Harness | `AGENTS.md`, `CLAUDE.md`; local overrides can use `AGENTS.local.md`, `CLAUDE.local.md` | Yes | It loads the user-level `$DSH_HOME/AGENTS.md` first. It then loads matching files from the project root to the current working directory. More specific instructions take priority. This is a DeepSeek Harness feature. See the [DeepSeek Harness docs](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/context/agent-instructions/README.md). |
| DeepSeek API / DeepSeek models | No standard project rules file | Not applicable | The model API does not scan project directories. When DeepSeek is the backend for Claude Code, GitHub Copilot, OpenCode, or another tool, that agent tool loads the project rules. See the [DeepSeek agent integration docs](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code). |
| Doubao models | No standard project rules file | Not applicable | As of the date above, official Doubao model docs do not state that the API scans `AGENTS.md`. When using Doubao through an IDE or agent framework, follow that tool’s project rule system. |
| TRAE / Doubao coding tools | `AGENTS.md`, `project_rules.md`, `user_rules.md`, and others | Yes, when needed | The project-root `AGENTS.md` can hold project rules. When the agent mentions or reads files in a subdirectory, it also includes rule files in that directory, including `AGENTS.md`. TRAE also supports its own Rules. The priority is: user input > custom agent prompt > `user_rules.md` > `project_rules.md`. See the [TRAE changelog](https://www.trae.ai/changelog) and [TRAE Rules guide](https://www.trae.ai/blog/trae_tutorial_0825?v=1). |
