---
title: "课程 5 - 自定义并使用 quality-checks 技能"
description: "了解现有的 quality-checks 技能、自定义其报告格式，并使用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不仅仅是编写代码。我们已经手动验证了代码是否可用，并通过指令文件确保代码遵循规范。接下来还要考虑测试、lint 和持续集成 (CI) 的其他环节。

这类任务适合使用**智能体技能**。技能可以帮助 Copilot 了解如何正确执行这些操作。

本课程将：

- 浏览现有的 `quality-checks` 技能；
- 自定义技能结果的格式；
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望优化报告，使结果更易于阅读。

## 指令、脚本和资源

智能体技能将可复用的任务指令、可执行脚本和辅助资源打包在一起，供智能体按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含 Markdown 文件 `SKILL.md`。该 Markdown 文件包含定义技能名称和说明的前置数据、技能功能概述以及调用技能的指导。文件夹还可以包含技能运行时使用的脚本和其他资源。

> [!NOTE]
> 技能不一定需要包含其他文件或文件夹。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它使用项目现有命令。

技能可以位于项目的 `.github/skills` 文件夹中，作为存储库资源由团队共享和复用；也可以放在用户技能目录 `~/.copilot/skills` 中。

## 浏览技能

浏览 Tailspin Toys 团队创建的 `quality-checks` 技能，该技能用于运行单元测试、lint 和类型检查。

1. 返回 Codespace，在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读文件顶部的 `name` 和 `description`。技能说明有助于 Copilot 判断何时调用该技能。
3. 阅读指令，了解它们如何引导 Copilot 完成测试和 lint。
4. 注意技能中尚未包含 **Results output formatting** 章节。

## 修改前运行技能

让 Copilot 运行技能中的三项检查。

1. 返回 Interactive 模式下的筛选对话。
2. 使用以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 记下最后生成的报告。

## 自定义报告

希望报告能说明运行了哪些操作、是否成功，以及工具实际报告的结果。更新技能，使它生成这样的报告。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下章节：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

更新后，查看 Copilot CLI 如何使用该技能。它可以在不重启对话的情况下重新加载已编辑的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与先前完全相同的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 记下报告，并与第一次生成的报告进行比较。

## 总结和下一步

你已自定义并使用现有智能体技能。本课程中，你：

- 浏览了用于运行单元测试、lint 和类型检查的 `quality-checks` 技能；
- 自定义了结果格式；
- 重新加载并运行了技能。

筛选功能 PR 也会包含此更改。接下来通过 [Playwright MCP 服务器][next-lesson]，让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，不是本课程的额外任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表和配套导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
