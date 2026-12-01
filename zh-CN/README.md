# Agent Default Rules

[![Switch to English](https://img.shields.io/badge/English-blue)](../README.md) <a><img alt="简体中文（当前语言）" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-grey"></a> [![许可证：MIT](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-blue)](../LICENSE) [![模板：4 类](https://img.shields.io/badge/%E6%A8%A1%E6%9D%BF-4%20%E7%B1%BB-blue)](#规则分类) [![下载 ZIP](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-ZIP-brightgreen?logo=github)](https://github.com/Stephan1108/agent-rules-kit/archive/refs/heads/main.zip)

面向编码、研究、图片生成和产品设计的中英双语 `AGENTS.md` 可复用模板。

将一份规则文件加入项目，即可让 AI Agent 在每个新对话中获得一致的工作边界、项目上下文和完成标准。这些模板旨在减少重复提示、规则遗漏和无关返工。

![Agent Default Rules](../Resource/cover.png)

## 快速开始

1. 根据任务选择规则文件：

   - **General** · [查看模板](General/AGENTS.md) · [获取原文](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/zh-CN/General/AGENTS.md)
   - **Coding** · [查看模板](Coding/AGENTS.md) · [获取原文](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/zh-CN/Coding/AGENTS.md)
   - **Image** · [查看模板](Image/AGENTS.md) · [获取原文](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/zh-CN/Image/AGENTS.md)
   - **Product Design** · [查看模板](Product-Design/AGENTS.md) · [获取原文](https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/zh-CN/Product-Design/AGENTS.md)

2. 将所选文件以 `AGENTS.md` 为文件名放入项目根目录：

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

无需克隆仓库，直接下载到当前项目（可将 `Coding` 替换为 `General`、`Image` 或 `Product-Design`）：

```bash
curl -fsSL https://raw.githubusercontent.com/Stephan1108/agent-rules-kit/main/zh-CN/Coding/AGENTS.md -o AGENTS.md
```

如果已克隆本仓库，也可以从本地复制模板：

```bash
cp zh-CN/Coding/AGENTS.md /path/to/your-project/AGENTS.md
```

3. 根据项目补充真实的验证命令、架构说明、业务规则和约束。通用默认规则应保持精炼；详细项目资料建议放在独立文档并通过链接引用，避免全部塞入规则文件。

> `AGENTS.md` 属于持续生效的项目指令，不是针对单一任务的 Agent Skill。Agent Skill 通常使用 `SKILL.md`，更适合带有独立流程和资源的可重复工作。

## 规则分类

本项目按任务类型维护四组规则：

| 分类 | 适用场景 | 文档 |
| --- | --- | --- |
| General | 通用分析、研究、写作与日常 Agent 任务 | [查看 General 文档](General/README.md) |
| Coding | 软件开发、代码审查、调试、测试和重构 | [查看 Coding 文档](Coding/README.md) |
| Image | 图片生成、图片编辑与视觉素材制作 | [查看 Image 文档](Image/README.md) |
| Product Design | 产品设计、界面设计、交互设计和设计评审 | [查看 Product Design 文档](Product-Design/README.md) |

### 组合使用多套规则

全栈或前端项目往往同时涉及编码与界面设计。不建议把两份完整模板直接拼进同一个文件（会造成范围控制与确认条款重复），推荐在仓库根目录放置主规则，在对应子目录只补充领域独有的约束：

```text
your-project/
├── AGENTS.md               # 仓库级 Coding 主规则
└── src/
    └── ui/
        └── AGENTS.md       # 从 Product Design 抽取的状态覆盖、Token 与可访问性规则
```

## 设计目标

- **默认生效**：把稳定规则放入 Agent 文档，让每个新对话都加载同一套基准指令。
- **单一来源**：通用规则只维护一份。
- **分层管理**：根目录保存项目级规则，子目录只补充该目录独有的约束。
- **明确边界**：默认规则指导 Agent 的行为，但不覆盖系统、开发者或用户的直接指令。
- **控制上下文**：规则保持简洁；详细业务知识放入独立文档，并从主规则文件持续引用。

## 跨 Agent 配置

如果团队同时使用多种 Agent 工具，建议把 `AGENTS.md` 作为通用规则的单一来源：

```text
your-project/
├── AGENTS.md      # 通用项目规则
├── CLAUDE.md      # 为 Claude Code 导入 AGENTS.md
├── src/
└── tests/
```

对于原生支持 `AGENTS.md` 的工具，将文件放到项目根目录即可。默认读取其他入口文件的工具可以通过导入或配置指向同一份规则。例如在 `CLAUDE.md` 中：

```md
<!-- CLAUDE.md -->
@AGENTS.md

## Claude Code 专属规则

- 仅在确有必要时添加工具专属说明。
```

需要强调的是：`AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 和 `QWEN.md` 的自动加载属于 **Agent 工具或运行框架** 的能力，不是底层大模型 API 自行扫描文件系统的能力。同一个模型接入不同 IDE 或 CLI Agent 时，应遵循当前工具的加载规则。

如果某个工具要求独立规则文件且不支持导入或配置映射，应从通用规则源自动生成或同步该文件，避免手工维护多份副本导致规则漂移。

## Agent 工具兼容性

以下内容依据截至 2026 年 11 月核实的官方文档或官方仓库整理。产品迭代可能改变文件名、加载范围或优先级，使用前可通过表中的官方链接核对最新说明。

| 产品 / Agent | 默认或兼容规则文件 | 子目录规则 | 使用差异与官方依据 |
| --- | --- | --- | --- |
| Codex | `AGENTS.md`、`AGENTS.override.md` | 是 | 从项目根目录到当前工作目录逐层聚合指令，更具体的文件排在后面；同一目录可使用 `AGENTS.override.md` 覆盖常规项目指令。参见 [OpenAI：Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) 与 [AGENTS.md](https://agents.md/)。 |
| Claude Code | `CLAUDE.md`、`CLAUDE.local.md` | 是 | 从父目录到当前工作目录逐层加载，更深层子目录在读取时按需加入。默认读取 `CLAUDE.md` 而非 `AGENTS.md`，可在 `CLAUDE.md` 中通过 `@AGENTS.md` 导入。参见 [Claude Code 官方文档](https://code.claude.com/docs/zh-CN/memory)。 |
| Cursor | `AGENTS.md`、`.cursor/rules/*.mdc` | 是 | 原生支持根目录与子目录中的纯 Markdown `AGENTS.md`，子目录规则自动作用于对应子树且优先级更高；需要按文件通配符（glob）或条件触发时可配合 `.cursor/rules/*.mdc`。参见 [Cursor Rules 官方文档](https://docs.cursor.com/context/rules)。 |
| GitHub Copilot | `AGENTS.md`、`.github/copilot-instructions.md`、`.github/instructions/*.instructions.md` | 是 | 在 Copilot Coding Agent、CLI、IDE 对话和代码审查中支持根目录与嵌套 `AGENTS.md`，与 `.github/copilot-instructions.md` 并存并按就近原则匹配子目录规则。参见 [GitHub Copilot 自定义指令文档](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)。 |
| Google Antigravity | `AGENTS.md`、`GEMINI.md`、`.agents/rules/*.md` | 是 | 从当前工作目录向上遍历至仓库根目录，分层发现并加载 `AGENTS.md`、`GEMINI.md` 以及 `.agents/rules/` 中的工作区规则。参见 [Antigravity Rules 官方文档](https://antigravity.google/docs/rules)。 |
| Gemini CLI | `GEMINI.md`；可通过配置兼容 `AGENTS.md` | 是 | 默认分层加载 `~/.gemini/GEMINI.md`、项目根目录和子目录中的 `GEMINI.md`；在 `.gemini/settings.json` 中配置 `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` 即可直接读取 `AGENTS.md`。参见 [Gemini CLI 官方仓库](https://github.com/google-gemini/gemini-cli)。 |
| OpenCode | `AGENTS.md`，回退兼容 `CLAUDE.md` | 是 | 分层加载全局 `~/.config/opencode/AGENTS.md` 与项目 `AGENTS.md`；未找到 `AGENTS.md` 时自动回退读取 `CLAUDE.md`，并支持在 `opencode.json` 中配置额外规则路径。参见 [OpenCode Rules 官方文档](https://opencode.ai/docs/rules/)。 |
| Qwen Code | `QWEN.md`，兼容 `AGENTS.md` | 是 | 官方称为“层级式指令上下文”，按从通用到具体的顺序合并，更具体的内容补充或覆盖宽泛规则；已有 `AGENTS.md` 的仓库无需重复维护。参见 [Qwen Code：Memory](https://qwenlm.github.io/qwen-code-docs/en/users/features/memory/) 和 [层级上下文配置](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/#context-files-hierarchical-instructional-context)。 |
| Kimi Code CLI | `AGENTS.md`，以及 Kimi 专属位置中的 `AGENTS.md` | 是 | 支持从 Git 项目根目录到当前工作目录的层级加载，包含沿途的 `AGENTS.md`，越深层的规则优先级越高。参见 [Kimi Code 官方文档](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html) 和 [官方更新记录](https://github.com/MoonshotAI/kimi-cli/blob/main/CHANGELOG.md)。 |
| DeepSeek Harness | `AGENTS.md`、`CLAUDE.md` 及 `.local.md` 本地覆盖文件 | 是 | 先加载用户级 `$DSH_HOME/AGENTS.md`，再从项目根目录到当前工作目录加载候选文件，更具体的指令优先于宽泛指令。参见 [DeepSeek Harness 官方说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/context/agent-instructions/README.md)。 |
| TRAE / 豆包系编程工具 | `AGENTS.md`、`project_rules.md`、`user_rules.md` | 是（按需） | 项目根目录的 `AGENTS.md` 可作为项目规则使用；当 Agent 提及或读取子目录文件时自动纳入该子目录规则文件，并保留专属 Rules（`user_rules.md` > `project_rules.md`）。参见 [TRAE 更新记录](https://www.trae.ai/changelog) 和 [TRAE Rules 官方说明](https://www.trae.ai/blog/trae_tutorial_0825?v=1)。 |
| DeepSeek API / DeepSeek 模型 | 无固定项目规则文件 | 不适用 | 模型 API 本身不扫描项目目录。将 DeepSeek 作为 Claude Code、GitHub Copilot 或 OpenCode 等工具的后端时，项目指令由所使用的 Agent 工具加载。参见 [DeepSeek Agent 工具接入文档](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code)。 |
| 豆包模型 | 无固定项目规则文件 | 不适用 | 豆包模型底层 API 不会自行扫描 `AGENTS.md`。通过 IDE 或 Agent 框架使用豆包模型时，应以对应工具的项目规则机制为准。 |
