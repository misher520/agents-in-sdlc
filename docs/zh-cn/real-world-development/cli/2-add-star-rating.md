---
title: "课程 2 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审阅更改，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，现在可以为项目做第一次更改了。先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。让智能体显示评分、审阅更改，然后将其作为第一个拉取请求合并。

本课程将：

- 在功能分支上开始一个专注的 Copilot 对话；
- 让智能体对项目进行小幅修改；
- 使用 `/diff` 审阅更改；
- 运行应用，在转发的浏览器中确认更改；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，且详情页已显示评分。但主页上的游戏卡片只显示名称、类别、发行商和说明。作为热身练习，让智能体在每张卡片上显示现有评分。这项更改很小且独立，非常适合第一次会话。

## 对话的组成

**对话**是你与 Copilot CLI 一起处理任务的空间。与 Copilot app 不同，普通 CLI 对话会使用终端当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话可让你稍后回到同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

对话中会显示三类内容：你的提示和智能体回复、智能体探索和编辑文件时使用的工具，以及可通过 `/diff` 检查的更改。

## 开始对话并请求更改

开始新的对话，实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未运行，请执行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、查找显示游戏详情的文件并生成所需代码。现在，你已使用 Copilot CLI 添加了新功能。

## 审阅差异

所有 AI 生成的更改都应在合并前审阅，即使改动很小也不例外。现在就在 Copilot CLI 中查看更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认游戏卡片在有评分时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种情况。
4. 审阅 Copilot 运行的检查结果，并要求它修复任何失败。
5. 完成审阅后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性，因此生成的确切代码可能不同。请审阅实际行为，而不是要求实现与示例完全一致。

## 检查更改

不能只阅读代码就假定它能正常运行。请让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的 UI。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示五分制评分。
4. 返回 Copilot，让它停止启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已完成，现在创建拉取请求 (PR)，将代码合并到项目中。

1. 让默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 在 Copilot CLI 中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择显示的 URL，以打开 PR。
4. 审阅更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和下一步

恭喜！你已使用 GitHub Copilot CLI 发布了第一项更改。具体来说，你：

- 在功能分支上开始了专注的 Copilot 对话；
- 让智能体小幅修改游戏卡片；
- 使用 `/diff` 审阅更改；
- 运行应用，在转发的浏览器中确认星级评分；
- 创建并合并了第一个拉取请求。

接下来从筛选议题开始，并使用 Plan 和 Autopilot 模式[构建更大型的功能][next-lesson]。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
