---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可以创建针对开发工作流中特定任务或领域的专用 AI 助手。通过在存储库 `.github/agents` 文件夹中定义 Markdown 文件，可以为 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，帮助它更有效地完成特定类型的工作。团队可以将专业知识固化为可复用的智能体，例如确保符合 [WCAG][wcag] 的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可以全局存放在 `~/.copilot/agents`。每个文件都包含至少具有 `name` 和 `description` 字段的 YAML 前置数据，后面接定义智能体行为、专业知识和指令的 Markdown 提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]存在一定的逻辑重叠。它们都主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可在工作中编排技能乃至其他智能体。本实验中的无障碍自定义智能体会根据无障碍准则审阅并更新网站；在此过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。与其他 AI 场景一样，应通过测试和迭代找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义智能体了解：

- 如何定义自定义智能体；
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都无障碍访问，不受视觉能力或偏好影响。近期用户反馈指出，当前深色主题的文字与背景对比度不足，部分用户难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

无障碍至关重要，因此希望尽快实现此功能。本练习将使用自定义智能体生成相关功能。

## 审阅无障碍自定义智能体

本实验已为你创建了无障碍自定义智能体。先审阅其内容，了解它将如何指导 Copilot。

返回 codespace，然后查看无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML 前置数据。

> [!CAUTION]
> 自定义智能体的前置数据中必须包含 `name` 和 `description`。

3. 接下来浏览其他章节，了解其中介绍的内容：
   - 生成无障碍网站代码时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见问题和错误列表。

## 创建并分配议题

使命控制中心是管理当前环境中所有智能体的中心位置。可以在此将任务分配给 Copilot 云智能体、监控任务，甚至重定向或补充说明。现在将创建高对比度模式的任务并分配给 Copilot。

1. 导航到存储库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue** 创建议题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![显示已选中自定义智能体和无障碍智能体的云智能体分配屏幕截图](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务。

## 总结和下一步

本课介绍了 GitHub Copilot 中针对特定任务和领域定制的[自定义智能体][custom-agents]。借助自定义智能体，可以将团队的专业知识和标准固化为可复用的智能体，帮助 Copilot 更有效地完成特定类型的工作。

你了解了以下概念：

- 如何定义自定义智能体；
- 如何将任务分配给自定义智能体。

Copilot 正在处理高对比度模式，接下来将在使命控制中心[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
