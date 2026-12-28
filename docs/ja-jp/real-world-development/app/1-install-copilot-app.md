---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイック チャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに使えます。すべての作業を自分で行うのではなく、分離された各ワークスペースで複数のエージェントを並列に指示したり、繰り返しのタスクを自動化したりするワークフロー向けに設計されています。Node.js をインストールし、プロジェクトのコピーを用意したので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートで用意されたバックログを含め、ワークスペースを確認します。
- クイック チャットを試して、アプリ自体について質問します。

## シナリオ

チームは、増え続けるバックログに取り組むため AI エージェントを導入しています。Copilot app では、Issue の選択、エージェントの実行、変更のレビュー、プル リクエストのマージを一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、またはいずれかの有料プラン (Pro、Pro+、Business、Enterprise) を使用してください。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 用のバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用しているプラットフォーム向けのアプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後にアプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com のアカウントでサインインする手順に従います。データ所在地に対応した GitHub Enterprise Cloud を使う場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選びます。[Enterprise Server のサインイン ガイド][ghes-sign-in]の説明に従い、ブラウザーでアプリを承認します。

5. オンボーディングでリポジトリの選択を求められたら、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択をスキップし、オンボーディングの後に追加することもできます。
6. テーマを選択するよう求められたら選び、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。すでに一覧にある場合、再度追加する必要はありません。
8. まだリポジトリが接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録したオーナー名とリポジトリ名を使います。
9. サイドバーにリポジトリが表示されていることを確認します。このレイアウトでは、`tailspin-toys` のようなリポジトリ フォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認します。サイドバーには主に次の領域があります。

- **New** - ここから Copilot との新しいチャット セッションを開始できます。
- **Pull requests** - アプリの GitHub ネイティブ統合で表示されるプル リクエストです。アプリを離れずに、プル リクエストを参照・絞り込み、CI の状態を確認してレビューできます。
- **Issues** - 同じように表示される Issue です。Issue を参照・絞り込み、Issue からセッションを開始できます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みエージェント タスクです。To Do リストや定期的なプロジェクト保守など、面倒な作業の管理に役立ちます。まとめでは次のステップとして紹介し、別の演習にはしません。
- **Customize** - MCP サーバー、プラグイン、スキルなどのコンポーネントを追加し、Copilot app の機能を拡張します。Playwright MCP の構成に使います。
- **Chats** — ブランチや専用の作業環境を必要としない、質問やブレインストーミング向けの軽量な会話です。最初のチャットを開始すると、このセクションが表示されます。表示されていない場合は、**Sessions** の横にある **+** を選び、最初のチャットを開始します。
- **Sessions** — リポジトリのフォルダーとエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ ビューが開き、その下のセッションを選ぶと該当する会話に戻ります。各セッションは分離された独自の作業環境で実行されるため、変更が競合することなく複数のセッションを同時に実行できます。星評価を追加するレッスンで最初のセッションを開始します。

ワークショップを進めながら、ワークスペースの各領域を確認していきます。

> [!TIP]
> 迷ったときは Copilot に質問しましょう。操作方法が分からない場合や、何かが可能かどうか知りたい場合は、Copilot に尋ねると案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も例外ではありません。テンプレートから作成したときに用意されたバックログを確認します。

1. サイドバーの **Sessions** で、個々のセッションではなく Tailspin Toys のリポジトリ フォルダーを選択します。次に、リポジトリの上部ナビゲーションで **Issues** を選びます。
2. Issue 番号を決めつけず、次のタイトルで探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選んで詳細を読みます。各 Issue からエージェント セッションを開始できます。最初の小さな変更を完了した後、絞り込みの Issue から作業を開始します。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動で絞り込まれ、Copilot app に追加したリポジトリの項目だけが表示されます。他のリポジトリの作業項目を見るには、そのリポジトリをアプリに追加してください。

## クイック チャットを試す

アプリに慣れるには、アプリ自体について質問するとよいでしょう。**クイック チャット**を使うと、ブランチや worktree を作成せずに質問やブレインストーミングができます。セッションを開始するほどではない、その場限りの質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選択し、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選んで最初のチャットを開始します。その後 **Chats** が表示されます。
2. セッションの仕組みについてアプリに質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各セッションが分離された独自の git worktree で実行されるため、変更を競合させずに複数のエージェントを並列で動かせることが分かります。会話は続けることも、いつでも新しいチャットを始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースを確認し、**Issues** で用意されたバックログを見つける。
- クイック チャットで、その場限りの簡単な質問をする。

次は[最初のエージェント セッションを開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
