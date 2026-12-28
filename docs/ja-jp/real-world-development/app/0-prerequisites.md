---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Tailspin Toys プロジェクト用の Node.js をインストールし、テンプレートからリポジトリのコピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub の両方を一元的に扱うデスクトップ アプリです。Issue やプル リクエストにすばやくアクセスでき、GitHub Copilot を使った開発も行えます。このワークショップでは、自分のコンピューターで Astro ベースの Tailspin Toys アプリを更新します。始める前に、Node.js がローカルにインストールされていることを確認してから、Copilot app をインストールします。

このレッスンでは、次のことを行います。

- プロジェクトのテストをコンピューターで実行できるように Node.js をインストールします。
- テンプレートから Tailspin Toys プロジェクトのコピーを作成します。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を構築させ、Tailspin Toys のテスト スイートをローカルで実行します。そのためには [**Node.js**][nodejs] が必要です。プロジェクトに必要なランタイムは Node.js だけです。現在の **LTS** リリースをインストールしてください。

すべてのプラットフォームで、公式インストーラーを使うのが最も簡単です。

1. Windows Terminal、macOS のターミナル、または普段使用しているターミナルを開きます。
2. 次のコマンドを実行して、インストールされている Node.js のバージョンを確認します。

   ```shell
   node --version
   npm --version
   ```

3. どちらのコマンドも成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js がインストールされていない場合、または更新が必要な場合にのみ、以降の手順を実行してください。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. 使用しているオペレーティング システム向けの **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定をそのまま使います。Windows では、**Add to PATH** を選択したままにします。
7. インストール後に、新しいターミナル ウィンドウを開きます。
8. 新しいターミナルで次のコマンドを実行して、インストールを確認します。

   ```bash
   node --version
   npm --version
   ```

9. インストールされた Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段使うターミナルで成功しても、アプリから利用できるとは限りません。Node.js のインストールや PATH の変更後は、アプリを完全に終了して再起動してください。セッション内でどちらかのコマンドが引き続き失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認してください。

> [!IMPORTANT]
> 各 worktree には、プロジェクトの依存関係と E2E チェック用の Playwright Chromium も必要です。worktree の準備では Tailspin Toys リポジトリの README に従い、インストールの要求は内容を確認してから承認してください。

## ラボ リポジトリをセットアップする

Tailspin Toys プロジェクトの自分用コピーを使って作業します。[テンプレート リポジトリ][template-repository]から今すぐ作成してください。新しいリポジトリにはラボに必要なすべてのファイルが含まれます。次のレッスンでアプリに接続します。

1. 新しいブラウザー ウィンドウで、このラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` を開きます。
2. ラボ リポジトリのページで **Use this template** ボタンを選択し、**Create a new repository** を選択して自分用のコピーを作成します。

   ![ドロップダウンで「Create a new repository」が選択された「Use this template」ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受講している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成します。

   ![テンプレートに github-samples/tailspin-toys が指定され、リポジトリ名が入力された「Create a new repository」フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を記録します。後の演習で参照します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップ全体でこれらの Issue に取り組むため、自分で作成する必要はありません。

ワークショップのテンプレートの新しいコピーを使用してください。テンプレートには、リポジトリの命令、アプリケーション コード、テスト、quality-checks スキル、既存のキャンバス拡張機能が含まれています。ワークショップでは、スキルをカスタマイズし、QA エージェントを作成します。古いコピーを使う場合は、必要なファイルが含まれていることを進行役に確認してください。

## まとめと次のステップ

準備が整いました。このレッスンでは、次のことを行いました。

- プロジェクトをコンピューターでビルドおよびテストできるように Node.js をインストールしました。
- テンプレートから Tailspin Toys リポジトリのコピーを作成しました。

次は、[GitHub Copilot app をインストールし][next-lesson]、作成したリポジトリを接続して、ワークスペースを確認します。

## リソース

- [Node.js をダウンロードする][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#start-a-session-from-the-issue
