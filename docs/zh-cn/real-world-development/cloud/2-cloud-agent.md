---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎没有组织不受技术债务困扰，例如未解决的安全问题、需要更新的旧代码，或因时间不足而长期搁置的功能请求。GitHub Copilot 云智能体能够自主执行更新代码和添加功能等任务。智能体完成工作后，会生成供人工开发者审阅的草稿 PR。这样可以将繁琐任务交给智能体处理，加快开发流程，并让开发者专注于更重要的工作。

你将在本练习中使用 Copilot 云智能体：

- 自定义代码生成环境；
- 确保操作安全执行；
- 了解清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初负责创建网站第一版的承包商没有留下完善的文档，实际上文档几乎完全缺失。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望每个游戏详情页都显示同类别的其他游戏，方便用户继续浏览。他们暂时不需要完善的实现，只希望获得可用于用户体验验收测试的版本。目前这项工作会阻塞其他工作，不过还有优先级更高的议题。

这两项任务都可能很快被降级为低优先级任务，因此很适合分配给 Copilot 云智能体。云智能体可以异步处理它们，让开发者先做其他工作，然后再回来审阅 Copilot 的成果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。与人类开发者协作类似，可以通过多种方式分配工作，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。收到分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。任务进行中或完成后，都可以查看 Copilot 会话。准备好审阅解决方案时，它会在拉取请求中提及你。

## 指令范围要明确

GitHub Copilot 没有魔法，不能替代思考。即使看似简单的操作，深入分析后也可能很复杂，因此在[为 Copilot 云智能体界定任务范围时要谨慎][cloud-agent-best-practices]。可以把它视为 AI 结对编程伙伴：分阶段工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其对 Copilot 的指导作用。如果你已完成自定义指令练习，就已经看到 `.github/copilot-instructions.md` 的作用；如果还没有，现在可以快速查看一下。在将任务分配给 Copilot 云智能体之前，只读浏览存储库中已有的指令文件，以便之后观察它们的影响。

在存储库的 GitHub Web UI 中打开以下文件；如果已有运行中的 codespace，也可以在其中打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 章节，特别留意 TypeScript 规范和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` 前置数据，它将指令限定到符合 `**/*.test.ts` 的测试文件。

下一节将 `Code lacks documentation` 议题分配给云智能体时，观察生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 规范和文件注释头。这些内容来自你查看的指令文件。后续练习审阅 PR 时还会再次讨论这些指令。

## 为 Copilot 云智能体设置开发环境

无论谁负责编写代码，通常都需要设置特定环境和脚本，以确保一切就绪。将任务分配给 Copilot 时也一样，因为它会像软件工程师一样工作。

云智能体使用 [GitHub Actions][github-actions] 环境工作。你可以创建一个[专用设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在智能体开始工作前运行，以便它访问所需的开发工具和依赖项。实验环境已预先配置此工作流，确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充种子数据的单个 Astro 应用 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”标签页测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为*你的步骤*所需的最低权限。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果设置步骤中没有克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现已使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库种子数据，以便构建和测试有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来像普通 GitHub 工作流，但有几个关键要点：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求之前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器，它允许你从存储库的 **Actions** 标签页手动运行工作流。与其等待 Copilot 运行，不如用此方法测试工作流是否成功运行。

## 添加文档

大家都知道文档很重要，但许多项目的文档要么过期，要么完全缺失。这类技术债务往往一直得不到处理，会降低生产力，增加维护代码库或让新开发者加入团队的难度。Copilot 擅长编写文档，因此这是适合分配给 Copilot 云智能体的议题。它会在后台生成所需文档，你将在后续练习中审阅工作成果。

1. 在新浏览器标签页中导航到 github.com 上的存储库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue** 创建议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 标签页。
11. 打开新生成的拉取请求 (PR)，其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中暂时没有新 PR，请等待一两分钟并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办列表。

> [!NOTE]
> Copilot 生成待办列表可能需要几分钟，因为它正在创建环境（运行前面提到的工作流）、分析项目并确定解决问题的最佳方式。

13. 审阅待办列表及其将要执行的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适计划，以及创建代码。

这通常需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让我们能够专注于其他工作。接下来将利用这一点：先再分配一个任务给 Copilot 云智能体，然后编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏板块

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作：你可以专注于一组任务，同时让它处理另一组。为设计团队添加相关游戏板块可能不需要太久，但这段时间仍可以用于其他工作。现在把该任务分配给云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，你会在议题的第一条评论中看到一组 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。云智能体的工作方式类似软件工程师，因此无需一直监控；任务完成后再审阅即可。现在继续创建和使用自定义智能体。

## 总结和下一步

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给云智能体，让它异步执行任务。Copilot 可以帮助处理技术债务、创建新功能，或协助将代码从一种框架迁移到另一种框架。

你了解了以下概念：

- 自定义代码生成环境；
- 确保操作安全执行；
- 清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

云智能体正在后台工作，接下来将创建并使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以使用前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
