---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发者通常需要先找出所有相关文件，再进行修改、运行测试、调试、查找遗漏的文件并继续修改……这样的工作会不断重复。

Copilot 代理模式正是为此而设计的。

Copilot 代理模式可以在 IDE 中更自主地工作。它会先探索现有项目结构，再执行所需更新、运行测试等任务，并自动修复发现的问题。接下来将了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式与云智能体适用于不同的场景。代理模式在 IDE 中执行任务，便于快速反馈和交互；云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将介绍如何：

- 让 Copilot 代理模式探索项目、识别相关文件并协调修改；
- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能；
- 在将代码合并到代码库之前，审阅 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增加，你希望用户能够按类别和发行商筛选游戏。上一练习已经添加发行商助手，接下来将使用 Copilot 代理模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在修改代码之前，先浏览 Tailspin Toys 网站，了解其当前功能。

此网站是一个采用开发者主题的桌游众筹平台，用户可以浏览游戏列表及详情。该网站是一个 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在前置数据中直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问助手位于 `src/lib/`，交互功能则通过使用标准 DOM API 的小型、作用域受限的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动 Astro 开发服务器。在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。上一练习结束后，当前分支应为 `main`。
2. 在 Codespace 中打开新终端，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示 URL 横幅，例如：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，提示打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，即可打开网站。

> [!NOTE]
> 在 codespace 中选择终端里的 localhost URL 时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 codespace 的私有隧道，网站服务器现在就在 codespace 中运行。

### 浏览网站

网站运行后，可以浏览其功能，主要包括：

- **主页**：显示桌游列表，包括名称、图片和说明。
- **游戏详情页**：选择游戏后会打开详情页，显示游戏名称、说明、发行商和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新的对话。每个练习会在相关步骤中说明模式和模型选择。

网站的初始实现已可正常运行，但还可以添加新功能。先查看待办事项。根据模板创建项目时，系统已自动创建一组议题；请让 GitHub Copilot 列出这些议题。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。此代理可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好任何特定模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此将它列为示例，以便代码建议尽可能一致。但由于大型语言模型具有概率性，你收到的建议可能与本工作坊所示不同，这是正常且预期的情况。

> [!NOTE]
> 由于大型语言模型具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，询问 GitHub 存储库中的待办议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 查看生成的议题列表。

Copilot 还根据它认为对用户最有用的程度为这些事项排了优先级。

## 审阅指令文件

让代理生成代码之前，先审阅为 Copilot 提供工作上下文的指令文件。本练习将使用[用户界面 (UI) 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了为网站添加功能时应遵循的方法。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中关于添加功能的整体指导，包括：
   - 架构概述；
   - 组件设计、可测试性和无障碍原则；
   - Astro、Tailwind CSS 和 Drizzle 等文件类型对应指令的链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于指令文件所在位置，因此可以复用指令、将复杂指令拆分成更小的文件，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行以下三项更新：

- 在数据层 (`src/lib/`) 中添加或完善其余筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页以加入筛选 UI。

此外，合并前必须运行并通过测试。Copilot 代理模式可以帮你完成这些工作。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![显示如何选择 UI 指令文件的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的代理下拉列表中仍选中 **Agent**。
4. 确认当前模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关代码。它应会找到数据层助手、UI 和测试，然后修改文件并运行测试。

   ![显示 Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等多项任务。根据任务和代码库的复杂程度，过程可能需要几分钟。期间，编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改旁都会显示 **Keep** 或 **Undo**，因此无需在工作过程中提前选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![显示 Copilot Chat 面板中要求用户确认运行测试的对话框屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能有测试暂时失败。这没有关系；Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且未检测到错误。

   ![显示完整 Copilot 代理模式 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 务必审阅 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站，在浏览器中体验新功能。
11. 确认功能正常并审阅代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和下一步

本练习介绍了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加功能。你已了解如何：

- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现功能；
- 让 Copilot 代理模式探索项目、识别相关文件并协调更改；
- 在将更改合并到代码库前，审阅 Copilot 代理模式生成的代码和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，然后为其创建拉取请求。

### 加分探索练习 - 实现分页

随着游戏列表增长，网站需要支持分页。使用本练习所学知识，提示 Copilot 为网站实现分页。编写提示时可考虑：

- 遵循现有最佳实践，包括使用现有指令文件；
- 确定分页方式，例如允许用户选择每页大小或固定每页大小；
- 提供必要指导，让 Copilot 按照预期实现功能；
- 根据需要迭代 Copilot 的更改，并提供上下文。这是使用 Copilot 的正常流程。

## 资源

- [Copilot 的 Ask、Edit 和 Agent 模式：功能和适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
