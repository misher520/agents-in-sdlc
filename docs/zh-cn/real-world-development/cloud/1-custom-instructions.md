---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

处理生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解背景信息，就需要确保这些上下文可以访问。[指令文件][instruction-files]可以提供这些指导，让 Copilot 不仅理解你想做什么，还理解应如何完成。

本练习将：

- 探索项目级上下文、编码准则和文档规范如何通过存储库自定义指令和路径限定指令文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中新增一条存储库范围的标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不会运行前后对比提示。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并排展示指令的影响。稍后审阅云智能体生成的拉取请求时，你将看到指令文件的作用。

## 指令文件

### 场景

Tailspin Toys 为开发实践制定了一套准则和要求，包括：

- 数据层始终需要单元测试；
- UI 应采用深色模式并具有现代感；
- 应通过 TSDoc 文档注释在代码中添加文档；
- 应在每个文件顶部添加注释块，说明文件用途。

通过使用指令文件，可以确保 Copilot 获得正确的信息，并根据上述实践完成任务。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使其更好地理解你的编码风格和需求。借助这项强大功能，可以引导 Copilot 提供更相关的建议和代码片段。可以指定首选编码约定、库以及希望包含的注释类型。指令既可以适用于整个存储库，也可以针对特定任务或文件类型。

指令文件有两种类型：

- `.github/copilot-instructions.md`：针对存储库的单个指令文件，发送给 Copilot 的**每个**请求都会使用。该文件应包含项目级信息，例如技术栈、项目概述、最佳实践，以及适用于大多数 Copilot Chat 或 CLI 请求的全局指导。
- `.github/instructions/*.instructions.md`：可以针对特定任务或文件类型创建的指令文件。例如，可以为 TypeScript 或 Astro 等语言提供指导，也可以为创建 UI 组件或一组单元测试等任务提供指导。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一个编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令，以及带有 `applyTo` 前置数据的 `*.instructions.md` 文件。
>
> 此外，Copilot 还[支持其他标准中的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本工作坊的范围，但示例项目展示了有代表性的做法。总体而言：

- 让 `copilot-instructions.md` 专注于项目级指导，例如正在构建的内容、项目结构和全局编码标准；
- 使用 `*.instructions.md` 文件针对文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供指导；
- 使用自然语言，让指导清晰易懂，并提供代码应如何（以及不应如何）编写的示例。

创建指令文件没有唯一的方法，使用 AI 也一样。通过实践可以逐步发现最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应配备完善的指令文件集合。浏览本项目的指令时，可以看到其中有针对[用户界面更新][ui-instructions]和 [Astro][astro-instructions] 等任务的文件。
>
> Copilot 也可以帮你生成指令文件。每种使用环境的操作方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关课程会在适用时介绍具体操作。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含大量指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot

## 浏览项目中的自定义指令文件

花些时间阅读此存储库提供的指令文件，其中包含一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。注意 **Code standards** 中嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的内容。注意 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 来确定指令适用的文件。例如，符合 `**/*.test.ts` 的任何 TypeScript 测试文件都会匹配。
5. 查看专门用于创建单元测试的指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意它指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。通过这种方式，可以将大型指令集合拆分成较小且可复用的文件，并提供 Copilot 可以遵循的示例。此处的路径相对于指令文件，而非存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 章节介绍了项目编码标准，但尚未要求代码中包含文档注释。接下来将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的存储库标准

接下来是本练习中唯一需要编辑的内容：添加一条项目范围的规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。云智能体稍后处理分配给它的议题时会读取这些指令。

编辑前，先创建一个分支（云智能体会从议题目标分支读取指令，但仍应清晰地提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加存储库编码标准可以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 章节，通常位于第 27 行附近。注意该部分介绍了项目编码标准，但尚未说明代码文档要求，因此生成的助手函数没有文档注释。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，指令文件可以放在存储库级别的 `.github/copilot-instructions.md` 中，提供全局指导；也可以使用 `*.instructions.md` 文件，针对语言、文件类型或任务提供指导。存储库级文件适合放置刚才添加的文档注释等项目级标准。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令文件。下一练习中将议题分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将这些指令合并到 `main`，云智能体才能使用它们。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习中，云智能体会读取已合并的指令来处理分配给它的议题。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。这里创建分支是为了让工作坊更贴近真实项目的处理方式。

## 总结和下一步

你已了解 Copilot 如何通过指令文件获取上下文，并向 `.github/copilot-instructions.md` 添加了新的存储库范围标准。后续云智能体生成的拉取请求中将体现此标准。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
