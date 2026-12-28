---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどありません。未解決のセキュリティの問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などの作業を自律的に実行するよう設計されています。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒なタスクを委任して開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを確認します。

- コードを生成する環境のカスタマイズ。
- 操作を安全に行う方法。
- 範囲を明確に定めた Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者がドキュメントを十分に整備しなかったため、コードにはドキュメントがほとんどありません。まず、アプリケーション内のエクスポートされた関数すべてに TSDoc のドキュメント コメントを追加します。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリの他のタイトルを表示し、利用者がゲームを探し続けられるようにします。まずは、UX の受け入れテストに使える基本的な実装を作成します。この作業は現在ブロッカーですが、優先度がさらに高い他の Issue もあります。

どちらも優先順位が下がりやすいタスクですが、Copilot cloud agent に適しています。エージェントが非同期で作業している間に別の作業を進め、後で戻って作業結果をレビューし、期待どおりであることを確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プル リクエストを作成し、環境をセットアップしてタスクに取り組みます。実行中でも完了後でも、Copilot のセッションを確認できます。提案されたソリューションのレビュー準備が整うと、プル リクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな操作にも、詳細を確認すると複雑な部分があります。[Copilot cloud agent に依頼するタスクの範囲を明確に定めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業しながら学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と Copilot の作業を導く方法を学びました。カスタム命令の演習をすでに行った場合は、`.github/copilot-instructions.md` の効果を確認済みです。まだの場合は、この機会にファイルを確認してください。cloud agent に作業を割り当てる前に、このリポジトリに含まれる命令ファイルを読み取り専用で確認し、後で PR をレビューするときにその影響を見つけられるようにします。

GitHub Web UI でリポジトリの次のファイルを開くか、起動済みの Codespace を使います。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に、TypeScript の規約と TSDoc のドキュメント コメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` ファイルに適用されます。

次の演習で **Code lacks documentation** Issue を cloud agent に割り当てると、生成された PR に TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーが含まれていることを確認できます。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent 用の開発環境をセットアップする

コードを作るときは、開発ツールや依存関係を利用できるように環境を準備します。Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェア エンジニアと同様に作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[セットアップ ワークフロー][setup-workflow]を作成すると、Copilot が作業を始める前に必要な開発ツールと依存関係を用意できます。このラボでは、事前にセットアップ済みの環境を使います。単一 Astro アプリ用に Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、移行とシードを行った SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできるようにします
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各ステップ*に必要な最小限の権限を設定します。Copilot は自分の操作に専用のトークンを使用します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体が Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストに必要なデータを用意するため、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

他の GitHub ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが 1 つ含まれています。このジョブは、Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずにセットアップが成功するかテストできます。

## ドキュメントを追加する

ドキュメントが重要だと誰もが理解していますが、情報が古いプロジェクトや、ドキュメントがほとんどないプロジェクトもあります。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成に役立つため、この Issue を Copilot cloud agent に割り当てます。エージェントはバックグラウンドで必要なドキュメントを生成します。後の演習で作業結果を確認します。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issue** タブを選択します。
3. **新しい Issue** を選択して、Issue 作成ダイアログを開きます。
4. **空の Issue** を選択して作成します。
5. **タイトル**に `Code lacks documentation` と入力します。
6. **説明**に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **作成**を選択して Issue を作成します。
8. 右側で **Copilot に割り当てる**を選択し、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **割り当てる**を選択します。
10. **プル リクエスト**タブを選択します。
11. 作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に新しい PR が表示されない場合は、少し待ってブラウザー ウィンドウを更新します。
12. 数分後に、Copilot が PR 内に TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot が TODO リストを作成するまで数分かかる場合があります。Copilot は環境を作成し (前述のワークフローを実行します)、プロジェクトを分析して、タスクに取り組む方法を決めています。

13. リストと、実行するタスクを確認します。
14. プル リクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **セッションを表示**を選択します。

   ![Copilot のセッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウを更新する必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて判断し、コードを作成する様子を確認できます。

この作業には数分かかる場合があります。Copilot cloud agent の主な目的の 1 つは、他の作業に集中できるよう、タスクを非同期で実行することです。この機能を活用し、もう 1 つのタスクを cloud agent に割り当てている間に、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の 1 つは作業を分担できることです。デザイン チーム用に関連ゲームのセクションを追加する作業に時間がかかる場合でも、その間に別のタスクを進められます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issue** タブを選択します。
3. **新しい Issue** を選択して Issue 作成ダイアログを開きます。
4. **空の Issue** を選択します。
5. **タイトル**に `Show related games on the game details page` と入力します。
6. **説明**に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **作成**を選択して Issue を作成します。
8. 右側で **Copilot に割り当てる**を選択し、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **割り当てる**を選択します。

まもなく Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常に監視する必要はありません。作業が終わったらレビューできます。次は、カスタム エージェントの作成と使用に移ります。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を使って、Issue を Copilot に割り当て、非同期に作業を実行できることを確認しました。cloud agent は技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに使えます。

この演習では、次のことを行いました。

- コードを生成する環境をカスタマイズする方法を確認しました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確に定めた Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、カスタム エージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用できます][cloud-agent-mcp]。前のモジュールでは、カスタム命令についても学びました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
