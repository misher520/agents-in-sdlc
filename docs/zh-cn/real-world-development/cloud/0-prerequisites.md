---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习之前，需要先完成准备工作。你将创建 Tailspin Toys 存储库的副本，并启动一个可以用来编辑指令文件并审阅云智能体工作成果的 [codespace][codespaces]。

## 设置实验存储库

若要创建用于编写代码的存储库副本，请根据[模板][template-repository]创建实例。新实例将包含实验所需的全部文件，并供你完成后续练习时使用。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面中选择 **Use this template** 按钮，以创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主导的研讨会，请按照导师提供的说明操作。否则，请在可访问 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中需要使用。

## 创建 codespace

接下来，你将使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可以直接在浏览器中编写、运行和调试代码，并提供支持多种编程语言、扩展和工具的完整 IDE。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 通常需要几分钟，比手动安装所有服务快得多。你可以利用这段时间探索 GitHub Copilot 的其他功能，下一步将继续介绍。

> [!CAUTION]
> 后续练习会再次使用此 codespace。暂时请将它保留在浏览器标签页中。

> [!NOTE]
> 本工作坊可以在 codespace 或本地 [dev container][dev-containers] 中运行。两者都会确保环境具备顺利完成实验所需的全部前置条件。如果你希望在本地运行，请打开克隆的存储库，出现提示时在 VS Code 中选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库副本，并开始创建后续与 Copilot 云智能体协作时使用的 codespace。

## 下一步

接下来，添加云智能体遵循的自定义指令。继续阅读[练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
