---
title: "课程 3 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 协商实现方案、使用 Autopilot 根据议题构建筛选功能，再通过 Interactive 模式审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已为项目添加了一项小功能，但较大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有工作流程，帮助团队以正确的方式构建正确的功能。本课程将开始一系列典型的代理驱动开发练习：从议题着手生成新功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 后续功能工作将沿用同一个对话和分支。通常，不同文件类型的工作会使用不同分支或 PR；本课程为了聚焦核心概念而简化了流程。

本课程将：

- 从 GitHub 议题开始新的 Copilot 对话；
- 在 Plan 模式中明确需求；
- 使用 Autopilot 模式实现新功能；
- 审阅代码；
- 在转发的浏览器中手动验证功能。

后续课程还会更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录不断增加，访问者需要按类别和发行商筛选游戏。待办议题说明了功能需求，但诸如如何组合类别等细节需要在编码前确认。你将先使用 Plan 模式确定这些决定，再授权 Autopilot 在明确范围内实现功能。

## 背景

将 AI 编码智能体引入开发流程不会改变软件开发的基本原则，反而会让这些原则更重要。大多数开发者的工作流程大致如下：

1. 从描述待办工作的议题开始。
2. 制定实现计划。
3. 编写并审阅代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审阅且持续集成检查成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但通常都与上述流程类似。

遵循这样的标准流程，可以确保 AI 生成的代码符合既定要求，并接受与手写代码相同的审查。

## 对话模式

**对话模式**决定了智能体可以自主工作的程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式之间切换：

- **Interactive**：你与智能体协作。智能体提出更改，并等待你的输入后再继续。
- **Plan**：智能体先制定计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并不断迭代，直到完成任务。

先使用 Plan 模式并审阅计划，然后使用 Autopilot 实现。

## 从议题开始

开始筛选工作前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 标签页。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，然后返回 **Session** 标签页。

此时提示应以 `#7`（或类似编号）开头。`#` 可以将 GitHub 上的议题或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

规划可以先明确实现功能或执行任务的方法，再交给 Copilot。复杂工作最好先花时间规划。切换到 Plan 模式，让 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会探索项目并确定最佳方案，以制定计划。

3. 过程中 Copilot 可能会询问筛选功能应如何工作。根据偏好回答即可，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审阅计划。
6. 要求 Copilot 修改任何与你决定不符的部分。

## 批准 Autopilot

计划已编写并审阅，现在开始实现。使用 Autopilot 让 Copilot 根据计划完成工作。

Autopilot 会让 Copilot 持续迭代，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你安装版本中含义相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 根据计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后可能立即开始实现，因此请先审阅计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再判断检查是否完成。

## 审阅并验证实现

生成的代码和其他代码一样，合并前都需要审阅。检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选实现和测试。
3. 将结果与议题及规划阶段作出的决定进行比较。
4. 审阅代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目运行的各项检查结果，并要求 Copilot 解决失败项。

## 体验新功能

代码看起来没问题，但实际能运行吗？像之前一样启动应用，通过 Codespaces 转发端口打开网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中商定的组合方式。
4. 确认重置行为和空结果行为符合议题要求及你的决定。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结和下一步

你已使用不同的对话模式构建并审阅功能。本课程中，你：

- 从 GitHub 议题开始了新的 Copilot 对话；
- 在 Plan 模式中明确了需求；
- 使用 Autopilot 模式实现了功能；
- 审阅了代码；
- 在转发的浏览器中手动验证了功能。

接下来通过[自定义指令][next-lesson]进一步了解如何生成符合文档规范的代码。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
