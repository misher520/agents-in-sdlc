---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审阅工作

在本实验中，你已与 GitHub Copilot 一起处理多项改善用户体验和添加功能的任务。你要求 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。接下来审阅代码更改，并在必要时向 Copilot 提供反馈，改进其工作。

### 场景

如前面多次强调的那样，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审阅生成的代码，并遵循正常的 DevOps 流程。因此，在为团队启用审查之前，先审阅 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能所做的更改。

## 安全与 GitHub Copilot 云智能体

Copilot 云智能体会异步且无人监督地执行任务，因此设置了一些安全限制以确保操作安全：

- Copilot 仅对存储库具有读取权限，对其用于编写代码的分支具有写入权限；
- 云智能体在 GitHub Actions 中运行，并创建独立、临时的工作环境；
- GitHub Actions 工作流必须由人工批准后才能运行；
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，其中包括 MCP 服务器。

## 审阅生成的文档

先查看 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)，即为代码添加文档的 PR。通过 GitHub.com 的标准 PR 界面完成审阅。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 在 github.com 上返回存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作。可能需要几分钟，可以利用这段时间休息或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 标签页并审阅更改。

    ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，包括新增的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 规范和文件注释头。这些要求来自你在练习 2 开始时查看的自定义指令文件。

6. 审阅更新并确认内容无误后，返回 **Conversation** 标签页并向下滚动。
7. 查看是否有工作流等待批准的状态指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应能在拉取请求的检查部分看到工作流已进入队列。如果一切顺利，单个 Astro 应用的项目检查应会通过。这可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作并非单向过程。你可以像提及团队成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动另一个会话来处理反馈。由于结果具有非确定性，无法提供固定的提示文本。可以要求 Copilot 更新的内容包括：

- 在每个代码文件顶部添加简短说明用途的注释头；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建介绍 Astro 应用结构的 README。

1. 在评论中提及 **@copilot**，要求它修改生成的文档。可以使用上述任一建议，也可以提出希望它在代码库中补充的其他文档。
2. 选择 **View Session**，查看 Copilot 执行更改。注意 Copilot 会启动新会话来更新内容。
3. 选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应会出现新的提交。
5. 选择 **Files changed** 标签页审阅更改。

如果需要，可以继续迭代，直到满意为止。满意后，可以将 PR 从草稿转换为准备就绪状态，并将其合并到 `main` 分支。

![将 PR 转换为准备审阅状态](../../../_images/ex7-ready-for-review.png)

## 审阅相关游戏功能

返回 Copilot 为“在游戏详情页显示相关游戏”议题生成的 PR。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests** 标签页。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 标签页，审阅生成的代码。
5. 审阅更新并确认内容无误后，返回 **Conversation** 标签页并向下滚动。
6. 查看是否有工作流等待批准的状态指示器。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 你应能在拉取请求的检查部分看到工作流已进入队列。如果一切顺利，单个 Astro 应用的项目检查应会通过。这可能需要几分钟。
9. **可选：**可以在 Codespace 中切换到此分支，手动测试相关游戏功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能。与之前一样，可以通过迭代要求云智能体更新。例如，可以要求 Copilot 调整显示相关游戏的数量，或添加注释头和 TSDoc 文档注释（请记住，此任务是在更新自定义指令**之前**分配的）。与之前一样，可以在 **Conversation** 标签页中添加评论，Copilot 会读取评论并启动新会话。

## 审阅无障碍功能

最后，审阅无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在使命控制中心请求的浅色模式。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests** 标签页。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 标签页，审阅生成的代码。
5. 审阅实现时，重点检查：
   - 用于切换模式的 UI 组件；
   - 使用本地存储保存用户偏好；
   - 高对比度和浅色模式相关的 CSS 或样式更改；
   - 无障碍属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审阅更新并确认内容无误后，返回 **Conversation** 标签页并向下滚动。
7. 查看是否有工作流等待批准的状态指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应能在拉取请求的检查部分看到工作流已进入队列。如果一切顺利，单个 Astro 应用的项目检查应会通过。这可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认它们按预期工作，并在页面重新加载后保留设置。

你已经看到无障碍自定义智能体如何帮助 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍问题或改进机会，可以像处理前面的 PR 一样，在评论中提及 **@copilot** 并要求它更新。

## 可选练习 - 继续委派

当你把真实待办事项交给云智能体并转而处理其他工作时，它最能发挥作用。为养成这种工作习惯，可以在存储库中创建更多议题并分配给 Copilot。示例：

- 在游戏详情页创建支持者兴趣表单；
- 为游戏列表页实现分页；
- 为数据访问助手添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。在这些课程中，你：

- **检查了此存储库提供的自定义指令文件**，以便稍后观察这些指令对云智能体输出的影响；
- **将议题分配给 Copilot 云智能体**，查看它如何设置环境、规划并异步执行任务；
- **创建并使用了自定义智能体**，实现无障碍功能并添加高对比度和浅色模式切换；
- **使用 Copilot 智能体页面作为使命控制中心**，监控并引导正在进行的无障碍会话；
- **审阅并迭代了云智能体的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 审阅和下一步

你已完成云智能体学习路径。若想继续探索，其他学习路径可以补充你在这里练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** — 在终端中通过 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge 以及可选的 `/delegate` 云智能体桥接，交付两项经过审阅的更改。

在自己的存储库中，可以尝试以下后续练习：

- 将重构或测试覆盖率议题分配给云智能体；
- 为其他领域创建自定义智能体；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
