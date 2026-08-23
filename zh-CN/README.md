# Agent Default Rules

[English](../README.md) | 简体中文

面向编码、研究、图片生成和产品设计的中英双语 `AGENTS.md` 可复用模板。

将一份规则文件加入项目，即可让 AI Agent 在每个新对话中获得一致的工作边界、项目上下文和完成标准。这些模板旨在减少重复提示、规则遗漏和无关返工。

![Agent Default Rules](../resource/cover.png)

## 快速开始

1. 根据任务选择规则文件：

   - [General AGENTS.md](General/AGENTS.md)
   - [Coding AGENTS.md](Coding/AGENTS.md)
   - [Image AGENTS.md](Image/AGENTS.md)
   - [Product Design AGENTS.md](Product-Design/AGENTS.md)

2. 下载所选文件，并以 `AGENTS.md` 为文件名放入项目根目录：

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

如果已经克隆本仓库，可以通过命令行复制模板。例如：

```bash
cp zh-CN/Coding/AGENTS.md /path/to/your-project/AGENTS.md
```

3. 根据项目补充真实的命令、架构说明、业务规则和约束。通用默认规则应保持简洁；详细项目资料应通过链接引用，避免全部复制进规则文件。

> `AGENTS.md` 属于持续生效的项目指令，不是针对单一任务的 Agent Skill。Agent Skill 通常使用 `SKILL.md`，更适合带有独立流程和资源的可重复工作。

## 规则分类

本项目按任务类型维护四组规则：

| 分类 | 适用场景 | 文档 |
| --- | --- | --- |
| General | 通用分析、研究、写作与日常 Agent 任务 | [查看 General 文档](General/README.md) |
| Coding | 软件开发、代码审查、调试、测试和重构 | [查看 Coding 文档](Coding/README.md) |
| Image | 图片生成、图片编辑与视觉素材制作 | [查看 Image 文档](Image/README.md) |
| Product Design | 产品设计、界面设计、交互设计和设计评审 | [查看 Product Design 文档](Product-Design/README.md) |

已提供 General、Coding、Image 和 Product Design 四组规则，可按项目或任务类型选择使用。

## 设计目标

- **默认生效**：把稳定规则放入 Agent 文档，让每个新对话都加载这个规则指令。
- **单一来源**：通用规则只维护一份。
- **分层管理**：根目录保存项目级规则，子目录只补充该目录独有的约束。
- **明确边界**：默认规则指导 Agent 的行为，但不覆盖系统、开发者或用户的直接指令。
- **控制上下文**：规则保持简洁；详细业务知识放入独立文档，并从主规则文件持续引用。

## 跨 Agent 配置

如果团队同时使用多种 Agent 工具，建议把 `AGENTS.md` 作为通用规则的单一来源：

```text
your-project/
├── AGENTS.md      # 通用项目规则
├── CLAUDE.md      # 导入 AGENTS.md
├── src/
└── tests/
```

对于原生支持 `AGENTS.md` 的工具，将文件放到项目根目录即可。使用专属入口文件的工具可以指向同一份规则。例如：

```md
<!-- CLAUDE.md -->
@AGENTS.md

## Claude Code 专属规则

- 仅在确有必要时添加工具专属说明。
```

需要强调的是：`AGENTS.md`、`CLAUDE.md` 和 `QWEN.md` 的自动加载属于 **Agent 工具或运行框架** 的能力，不是底层大模型 API 自行扫描文件系统的能力。同一个模型接入不同 Agent 工具时，应遵循当前工具的加载规则。

如果工具要求独立规则文件且不支持导入，应从通用规则源生成或同步该文件，避免手工维护多份内容导致规则漂移。

## Agent 工具兼容性

以下内容依据各产品截至 2026-08-23 的官方文档或官方仓库整理。产品更新可能改变文件名、加载范围或优先级，使用前可通过表中的链接核对最新说明。

| 产品 / Agent | 默认或兼容规则文件 | 子目录规则 | 使用差异与官方依据 |
| --- | --- | --- | --- |
| Codex | `AGENTS.md`、`AGENTS.override.md` | 是 | 从项目根目录到当前工作目录逐层聚合指令，更具体的文件排在后面；同一目录可使用 `AGENTS.override.md` 覆盖常规项目指令。参见 [OpenAI：Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)。 |
| Claude Code | `CLAUDE.md`、`CLAUDE.local.md` | 是 | 从父目录到当前工作目录逐层加载；当前工作目录下更深层的文件会在 Claude 读取该子目录时按需加入。Claude Code 明确读取 `CLAUDE.md` 而不是 `AGENTS.md`，可在 `CLAUDE.md` 中使用 `@AGENTS.md` 导入。参见 [Claude Code 官方文档](https://code.claude.com/docs/zh-CN/memory)。 |
| Qwen Code | `QWEN.md`，兼容 `AGENTS.md` | 是 | 官方将其称为“层级式指令上下文”；内容按从通用到具体的顺序合并，更具体的内容通常补充或覆盖宽泛规则。已有 `AGENTS.md` 的仓库无需重复维护。参见 [Qwen Code：Memory](https://qwenlm.github.io/qwen-code-docs/en/users/features/memory/) 和 [层级上下文配置](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/#context-files-hierarchical-instructional-context)。 |
| Kimi Code CLI | `AGENTS.md`，以及 Kimi 专属位置中的 `AGENTS.md` | 是 | 支持从 Git 项目根目录到当前工作目录的层级加载，包含沿途的 `AGENTS.md`；越深层的规则优先级越高。参见 [Kimi Code 官方文档](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html) 和 [官方更新记录](https://github.com/MoonshotAI/kimi-cli/blob/main/CHANGELOG.md)。 |
| DeepSeek Harness | `AGENTS.md`、`CLAUDE.md`；本地覆盖文件支持 `AGENTS.local.md`、`CLAUDE.local.md` | 是 | 先加载用户级 `$DSH_HOME/AGENTS.md`，再从项目根目录到当前工作目录加载候选文件；官方说明更具体的指令优先于宽泛指令。该能力属于 DeepSeek Harness。参见 [DeepSeek Harness 官方说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/context/agent-instructions/README.md)。 |
| DeepSeek API / DeepSeek 模型 | 无固定项目规则文件 | 不适用 | 模型 API 本身不扫描项目目录。将 DeepSeek 作为 Claude Code、GitHub Copilot 或 OpenCode 等工具的后端时，项目指令仍由所使用的 Agent 工具加载。参见 [DeepSeek Agent 工具接入文档](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)。 |
| 豆包模型 | 无固定项目规则文件 | 不适用 | 截至上述日期，未查到豆包模型官方文档声明其 API 会自动扫描 `AGENTS.md`。若通过 IDE 或 Agent 框架使用豆包模型，应以对应工具的项目规则机制为准。 |
| TRAE / 豆包系编程工具 | `AGENTS.md`、`project_rules.md`、`user_rules.md` 等 | 是（按需） | 项目根目录的 `AGENTS.md` 可作为项目规则使用；当 Agent 提及或读取子目录中的文件时，会自动纳入该子目录的规则文件（包括 `AGENTS.md`）。TRAE 仍保留专属 Rules，且其优先级为：用户输入 > 自定义 Agent 提示词 > `user_rules.md` > `project_rules.md`。参见 [TRAE 更新记录](https://www.trae.ai/changelog) 和 [TRAE Rules 官方说明](https://www.trae.ai/blog/trae_tutorial_0825?v=1)。 |
