---
title: "课程 7 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，整合议题需求、quality-checks 技能和 Playwright MCP。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在通过定义清晰 QA 流程的自定义智能体，整合这些能力。

本课程将：

- 了解自定义智能体如何与指令、技能和 MCP 工具协同工作；
- 创建并检查可复用的质量保证配置文件；
- 选择 QA 智能体，根据筛选议题审阅结果。

## 场景

Tailspin Toys 希望在创建拉取请求 (PR) 前，对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致的审阅。自定义智能体可以协调 QA 流程并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的各项自定义配置各有用途：存储库指令说明团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件指导 Copilot 如何使用这些能力评估需求并报告发现。配置文件不会替代其他配置，也不需要另开对话。

## 创建 QA 配置文件

创建功能 PR 前，让 Copilot 创建可复用的 QA 配置文件。该配置文件将定义 QA 要执行的检查和必须遵守的限制。

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 让默认智能体创建自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查其配置文件，确认 Copilot 准确记录了预期 QA 流程和限制。这样可以避免在只想验证功能时，智能体执行不完整或范围过大的操作。

1. 输入 `/diff`，打开 `.github/agents/qa.agent.md`。
2. 阅读前置数据。`description` 是必需项；`name` 为可选项，但添加它可以明确显示名称。
3. 阅读配置文件指令，确认 QA 会先检查需求、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据，修改实现代码前会征求同意，也不会提交更改或打开拉取请求。
5. 如果配置文件遗漏任何职责或限制，请让默认智能体先修改，再继续。

## 根据议题运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置文件后，恢复同一个筛选对话并选择 QA，这样它就能使用已有的议题和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能尚未显示在可用智能体列表中，但可以通过上述命令启用。

2. 使用以下提示让 QA 智能体审阅功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始工作。
4. 完成后，仔细阅读它生成的报告。

## 总结和下一步

你已在工作流程中加入可复用的专用角色并审阅其工作。本课程中，你：

- 了解了自定义智能体如何与指令、技能和 MCP 工具协同工作；
- 创建并检查了可复用的质量保证配置文件；
- 选择 QA 智能体，根据筛选议题审阅结果。

现在，实现、技能更新、QA 配置文件、测试和验证报告都已准备就绪。接下来将它们[整合到功能 PR 中并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
