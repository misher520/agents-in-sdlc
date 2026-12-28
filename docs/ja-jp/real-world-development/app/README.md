---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント主導の開発を 1 つの作業環境で行えます。並列のエージェント セッション、切り替え可能なセッション モード、共有キャンバス、GitHub Issue とプル リクエストのネイティブ管理機能を備えています。これには、リベース、レビューのフィードバック、継続的インテグレーション (CI) の修正、マージまでプル リクエストを導く **Agent Merge** も含まれます。

このワークショップでは、Tailspin Toys の一連のワークフローを進めます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと事前に用意されたバックログを確認します。
2. 星評価に対象を絞った変更を加え、ブラウザーでレビューして、最初のプル リクエスト (PR) を手動でマージします。
3. 絞り込みの Issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの命令を更新し、絞り込み機能に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーで絞り込み機能を確認します。
7. 品質保証 (QA) カスタム エージェントを作成して使い、要件、カバレッジ、検証の根拠を確認します。
8. 絞り込みの変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. キャンバスが利用可能か確認してから、Database Explorer を使い、リポジトリに保存するトリアージ キャンバスを作成してテストします。必要な機能が使えない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップを簡潔にするため、作成する PR は星評価と絞り込みの 2 つです。2 つ目の PR には、命令の更新、スキルの更新、QA プロファイル、テストを含めます。それぞれ更新した `main` から開始します。絞り込みと品質のワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを学びながら作業を積み重ねられます。最後のキャンバス演習は同じセッションに残し、PR ワークフローを繰り返さずに共有サーフェスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成する |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認する |
| [2. 星評価を追加する: まずは小さな改善から][ex2] | 最初の変更 | 既存の評価と null 時の代替表示を追加し、PR 1 をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で実装して Interactive モードでレビューする |
| [4. カスタム命令で Copilot を導く][ex4] | コンテキスト | 命令を確認して更新し、絞り込み機能に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を設定し、絞り込みの動作を調べる |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終的な検証の根拠を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 絞り込み、命令、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使う |
| [9. キャンバスを確認して作成する][ex9] | コラボレーション | Database Explorer を使ってから、リポジトリに保存するトリアージ キャンバスを作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加のリソースを振り返る |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで実行されます。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者は **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別です。

## 始める

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
