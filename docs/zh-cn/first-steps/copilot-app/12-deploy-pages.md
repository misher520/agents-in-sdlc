---
title: "课程 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审阅拉取请求并验证已发布的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但审阅更改并确认网站已上线仍由你负责。

本课程将：

- 要求 Copilot 配置 GitHub Pages 部署；
- 合并前审阅工作流和拉取请求；
- 跟踪部署并验证发布的网站。

## 场景

Space Quiz 已位于 GitHub 存储库中，但用户仍需要一种简单的尝试方式。使用 GitHub Pages 发布这个单文件网站，可以通过公共 URL 访问，无需添加服务器或运行时依赖。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送提示前，请审阅批准设置和目标存储库。使用 **Approve all** 时，不应预期另一个确认提示。

在 `space-quiz` 的 Copilot app 会话中发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审阅工作流和拉取请求

1. 确认只有在存储库不存在 README 时才添加 README。
2. 审阅拉取请求中的工作流构建、部署步骤、触发条件和权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 根据需要请求修正并审阅更新后的差异。在授权合并前等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审阅的拉取请求、更改存储库 Pages 设置并发布网站。仅在审阅完成并确认存储库和拉取请求后发送。

将 `<PR_NUMBER>` 替换为已审阅的拉取请求编号，然后发送单独的提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行并包含 Build website、Upload artifact 和 Deploy to Pages 步骤的 GitHub Actions Deploy website；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直至成功。
2. 打开报告的 URL，确认 Space Quiz 可以加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。部署成功且在线网站可加载之前，不应将任务视为完成。

## 总结和下一步

你的 Space Quiz 现已作为在线网站可用，并且你已亲自验证部署，而不仅仅依赖智能体的报告。继续阅读[课程 13：审阅和下一步][next-lesson]。

[next-lesson]: ../13-review/
