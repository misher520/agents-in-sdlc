---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可以创建针对开发工作流中特定任务或领域的专用 AI 助手。通过在存储库的 `.github/agents` 文件夹中定义智能体 Markdown 文件，可以为 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，从而帮助它更有效地完成特定类型的工作。团队可以将专业知识固化为可复用的智能体，例如确保符合 [WCAG][wcag] 的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以全局存放在 `~/.copilot/agents`。每个文件都包含至少具有 `name` 和 `description` 字段的 YAML 前置数据，后面接定义智能体行为、专业知识和指令的 Markdown 提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]有一些相似之处。它们都主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并且能够编排技能乃至其他智能体来完成工作。本实验中的无障碍自定义智能体会根据无障碍准则审阅并更新网站；在此过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。与其他 AI 场景一样，应通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都无障碍访问，不受视觉能力或偏好影响。近期用户反馈指出，当前深色主题的文字与背景对比度不足，部分用户难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

无障碍至关重要，因此希望尽快实现此功能。本练习将使用自定义智能体生成相关功能。

本练习将：

- 审阅现有的无障碍自定义智能体；
- 在 Copilot Chat 中使用无障碍智能体实现高对比度模式。

## 审阅无障碍自定义智能体

本实验已为你创建了无障碍自定义智能体。先审阅其内容，了解它将如何指导 Copilot。

返回 codespace，打开终端并从 `main` 创建一个用于无障碍工作的新分支（这样可以将筛选 PR 与本练习分开）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML 前置数据。

> [!CAUTION]
> 自定义智能体的前置数据中必须包含 `name` 和 `description`。

3. 查看接下来的章节，其中介绍：
   - 生成无障碍网站代码时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见问题和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的代理下拉列表中显示 `.github/agents` 中定义的所有自定义智能体。选择自定义智能体后，该 Chat 会话就会遵循该智能体的指令和工具配置。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新的对话。每个练习会在相关步骤中说明模式和模型选择。

1. 如果代理下拉列表中尚未选中 **Agent**，请先选择它。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部的代理下拉列表（默认情况下显示当前激活的代理 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 将探索代码库、提出更改并编辑项目文件。每次编辑都会以内联形式显示文件路径和差异，供你审阅。
6. 随着更改出现，**Files changed** 指示器会更新，显示智能体修改的文件。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际修改存储库中的文件，包括 Astro 组件、CSS 和相关测试。

下一课将审阅并引导这项进行中的工作。

## 总结和下一步

本课介绍了 GitHub Copilot 中针对特定任务和领域定制的[自定义智能体][custom-agents]。借助自定义智能体，可以将团队的专业知识和标准固化为可复用的智能体，帮助 Copilot 更有效地完成特定类型的工作。

你已了解：

- 如何定义自定义智能体；
- 如何在 Copilot Chat 代理模式中使用自定义智能体。

接下来，你将[监控并引导智能体的工作][next-lesson]，审阅实时更改并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
