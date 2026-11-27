# Agent Default Rules: Coding

[&larr; 回到目录](../README.md) | [English](../../English/Coding/README.md) | 简体中文

这是一套面向 AI Coding Agent 的默认协作规则。将规则文件放入项目后，支持项目指令文件的 Agent 可以在每个新对话中自动加载它，无需反复粘贴相同提示词。

规则主要解决以下问题：

- 用户只要求代码审查、排查原因或解释逻辑时，Agent 却直接动手改代码
- 在需求尚未明确时直接实施
- 把推测当成事实或业务规则
- 未经授权扩大修改范围
- 忽略现有配置、组件和工程约定
- 为简单需求引入不必要的抽象与复杂度

## 核心原则

- 审查、排查与架构咨询只给结论不改文件；请求明确且安全时直接实施，关键决策未确认时先提方案
- 配置优先，优先复用现有能力
- 区分事实与假设，不自行补全业务规则
- 只修改完成当前任务所必需的内容
- 保持实现简单、可验证，避免过度设计
- 声明完成前先验证结果
- 保留用户现有改动并保护敏感数据

这些规则用于约束 Agent 的默认工作方式，不替代用户在当前任务中的明确要求。若两者冲突，应以系统指令、开发者指令和用户的直接要求为准。

## 实际使用示例

**用户请求**

> 修复提交按钮，避免用户重复提交表单。

**Agent 应如何处理**

- 检查现有表单提交流程，定位重复请求的原因。
- 只进行阻止重复提交所需的最小修改。
- 复用现有请求、状态管理和组件模式。
- 保留用户尚未提交及与当前任务无关的改动。
- 声明完成前运行定向测试或直接行为验证。
- 将更大范围的重构机会单独说明，不在未经授权时直接实施。

**该示例避免的问题：**不必要地重写提交流程、引入推测性抽象、顺手进行无关重构，以及未经验证便声称完成。

## 下载和使用

[查看或下载 AGENTS.md](AGENTS.md)

将该文件复制到目标代码仓库的根目录：

```text
your-project/
├── AGENTS.md
├── src/
└── tests/
```

对于支持层级指令的 Agent，也可以在子目录中放置更具体的规则：

```text
your-project/
├── AGENTS.md              # 整个项目的默认规则
└── src/
    └── billing/
        └── AGENTS.md      # 仅适用于 billing 子树的补充规则
```

更具体的子目录规则应只写该目录独有的约束，避免重复父目录内容或制造冲突。

## 在不同编程 Agent 中使用

- **Codex、Cursor、GitHub Copilot、Google Antigravity、OpenCode、Kimi Code CLI、DeepSeek Harness**：可直接使用项目根目录（及子目录）中的 `AGENTS.md`。
- **Qwen Code**：默认规则文件是 `QWEN.md`，同时兼容读取已有的 `AGENTS.md`。
- **Gemini CLI**：默认读取 `GEMINI.md`；可在 `.gemini/settings.json` 中配置 `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` 直接复用 `AGENTS.md`。
- **Claude Code**：默认读取 `CLAUDE.md`；可在项目根目录创建 `CLAUDE.md` 并写入 `@AGENTS.md` 导入同一套规则。
- **TRAE**：支持项目根目录的 `AGENTS.md`，并在读取子目录文件时按需纳入子目录规则，可与 `project_rules.md`、`user_rules.md` 配合使用。

各产品的文件名、层级加载方式和官方资料见[Agent 工具兼容性表](../README.md#agent-工具兼容性)。

## 补充验证命令与业务规则

通用 Coding 规则只约束 Agent 的协作方式，具体仓库的构建测试命令与领域规则应按项目补充。建议在项目 `AGENTS.md` 底部追加如下简短段落（替换为真实命令与文档路径）：

```md
## 项目补充约定

- **验证命令：** 声明完成前按修改范围运行 `pnpm test`、`pnpm lint`、`pnpm typecheck`。
- **架构与业务规则：** 修改核心领域逻辑前先阅读 `docs/architecture.md` 与 `docs/business-rules.md`。
```
