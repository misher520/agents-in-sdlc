---
title: "课程 8 - 创建并合并功能 PR"
description: "一起审阅筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都保存在同一分支上。现在将它们一起审阅并创建拉取请求。之前你手动合并了星级评分 PR，这次将让 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 智能体拆分为几个 PR。为了简化本工作坊，筛选和质量工作流都保存在同一对话和分支中，并通过本 PR 一并提交。

本课程将：

- 了解 Agent Merge 及其如何自动化合并流程；
- 检查完整功能更改和验证证据；
- 创建筛选功能 PR；
- 审阅后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你已使用 Copilot 规划、实现和验证功能。Tailspin Toys 希望自动执行剩余 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动完成合并拉取请求前的剩余工作。启用后，Copilot 会处理阻止 PR 合并的问题，例如修复失败的持续集成 (CI) 检查、回复审查评论，以及在必要时变基；随后，如果存储库允许，它会启用 GitHub 自动合并。

此前你一直是自行选择 **Merge pull request**。现在 Agent Merge 可以代为处理。启用前，请先审阅工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

代码已完成，现在一起审阅、创建 PR，并让 Agent Merge 管理其余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建新 PR。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 将监控 PR 的持续集成流程。检查全部成功后，它会执行合并。
7. 确认 Copilot 显示了类似 "PR #14 was squash-merged successfully." 的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的批准、分支保护、合并队列、存储库设置或权限限制。如果操作受阻，请阅读报告的原因；存储库允许时，完成审阅后可手动合并。

## 总结和下一步

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。本课程中，你：

- 了解了 Agent Merge 及其如何自动化合并流程；
- 检查了完整功能更改和验证证据；
- 创建了筛选功能 PR；
- 审阅后启用 Agent Merge，并确认 PR 已合并。

接下来，[探索 Copilot CLI 的其他实用斜杠命令][next-lesson]，用于管理上下文、模型、会话共享和可选的云端委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
