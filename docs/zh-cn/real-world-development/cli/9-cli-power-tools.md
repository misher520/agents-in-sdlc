---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。这些命令提供高级功能、幕后信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在来看看其他实用命令。

本课程将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文；
- 使用 `/model` 浏览可用模型；
- 了解 `/share` 如何导出或共享会话；
- 探索并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流程已完成。现在了解其他能力，包括管理上下文、切换模型、共享会话，以及可选地委派工作给 [Copilot 云智能体][about-cloud-agent]。

## 浏览 Copilot CLI 上下文

处理大型或复杂任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可以使用斜杠命令自行查看或压缩上下文。

1. 返回 Codespace。如果 Copilot CLI 尚未打开，请从存储库根目录启动它。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌用量，以及系统指令、工具、消息和空闲空间所占的上下文。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就不长，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口逐渐填满时自动压缩上下文。需要自行选择压缩时机时，可以使用 `/compact`。如果要切换到不相关的任务并开始全新对话，请使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发者的偏好也各不相同。Copilot CLI 可以列出可用模型并供你选择。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和用量信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

与团队协作并分享经验有助于改进每个人使用 AI 工具的方式。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、生成可共享链接，或发布 GitHub gist。

1. 输入 `/help`，查看已安装版本中的 `/share` 选项。
2. 如果要共享此会话，请选择适合的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 将导出内容发送给他人或发布之前，请先审阅。会话导出内容可能包含提示、回复和项目详情。

发布链接或 gist 是可选操作。不要公开发布团队并不打算共享的存储库或对话内容。

## 可选：扩展工作或委派任务

核心工作坊已完成。Copilot CLI 还提供了一些用于处理大型任务的命令：

- `/fleet` 可以将独立子任务分配给多个子智能体并行运行；
- `/worktree` 可以为单独的任务创建隔离 Git 工作树；
- `/delegate` 可以将任务发送给异步工作的 Copilot 云智能体，它可能会创建拉取请求。

这些命令为可选项，因为它们可能会创建其他工作树或远程任务。尝试前请先创建范围明确的新任务，并通过常规工作流程审阅结果。如果希望深入了解异步智能体工作，请继续阅读[云智能体工作坊][cloud-workshop]。

## 总结和下一步

使用 Copilot CLI 斜杠命令可以配置工具、共享会话并查看后台运行情况。本课程中，你：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文；
- 使用 `/model` 浏览可用模型；
- 了解 `/share` 如何导出或共享会话；
- 探索了并行工作、工作树和委派给云智能体的可选命令。

Copilot CLI 还有更多斜杠命令值得探索。接下来[回顾所学内容][next-lesson]，并了解可继续学习的下一步。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
