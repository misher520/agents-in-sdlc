---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードで絞り込み機能を作成しました。プル リクエストを作成する前に、実際にブラウザーで動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する方法を学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot に MCP サーバーを使わせて、ブラウザーで絞り込み機能を手動でテストします。
- ブランチを公開して、絞り込み作業のプル リクエストを作成します。

## Model Context Protocol (MCP) とは

エージェント モードは、エディターの外にある機能にアクセスできると、さらに強力になります。Model Context Protocol (MCP) は、Copilot がそれを実現するための標準的なプロトコルです。エージェントが外部ツールやサービスと通信できます。

![エージェント モードの内部動作と、MCP サーバーや VS Code 拡張機能が提供するツールを含むコンテキスト、LLM、ツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントが外部ツールやサービスと通信できます。エージェントは MCP を通じて最新の情報 (リソース) にアクセスし、代わりに操作 (ツール) を実行できます。

ツールやリソースには、AI エージェントと外部サービスをつなぐ MCP サーバーを介してアクセスします。MCP サーバーは、AI エージェントと外部ツール (既存の API や NPM パッケージなどのローカル ツール) の通信を管理します。各 MCP サーバーは、エージェントが利用できる一連のツールとリソースを提供します。

よく使われている MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を利用できます。AI エージェントは、リポジトリの作成や更新、Issue とプル リクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。AI エージェントは Web ページを開き、フォームを入力し、ボタンを選択できます。

他にも、さまざまなツールやリソースにアクセスできる MCP サーバーがあります。GitHub はエコシステム内の MCP を見つけやすくし、貢献を促進するために [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> MCP サーバーは他の依存関係と同じように扱ってください。利用する前にソース コードを慎重に確認し、公開元を確かめ、セキュリティへの影響を検討してください。信頼できる MCP サーバーだけを使い、機密性の高いリソースや操作へのアクセスを許可する場合は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに構成されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot がバックログの Issue を読み取ることができました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が操作できるブラウザーを利用できます。作成した機能をテストするために使用します。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` エントリを追加します。ファイルは次のようになります。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモート サーバーの `github` とは異なり、`playwright` は**ローカル** サーバーです。VS Code はマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを指定すると、画面に表示されるウィンドウなしでブラウザーが動作します。デスクトップ画面がない Codespace ではこの指定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストに Playwright を使うため、必要なブラウザーはすでにインストールされている場合があります。ブラウザーがないと Copilot から報告された場合は、`npx playwright install chromium` を実行して再度試します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot がサーバーのツールを初めて使うときにサーバーを起動し、信頼するかどうかを確認します。

1. `.vscode/mcp.json` で、`playwright` エントリの上に表示される**開始**アクションを選択し、サーバーを起動します。これにより、構成が正しいことも確認できます。
2. サーバーを信頼するよう VS Code に求められたら、構成を確認し、信頼して起動できるようにします。

手動での起動は省略可能です。ここで起動しなくても、次の手順で Copilot がツールを使うときに、VS Code がサーバーを起動して信頼を確認します。

## 絞り込み機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が操作できる実際のブラウザーを利用できます。自分でアプリを操作して確認する代わりに、エージェントにページを開かせ、移動させ、フィルターを適用させて、結果を読み上げてもらえます。会話から離れず、機能が期待どおりに動くかをすばやく確認できます。

Playwright MCP サーバーは、スクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使って動作します。エージェントは支援技術と同じように、ボタン、リンク、リスト項目など、ラベル付きの構造化された要素を調べます。機能の確認をしながら、アクセシビリティの基本的な確認もできます。

サーバーを接続してアプリを実行した状態で、次のプロンプトを Copilot に送信し、絞り込み機能を試します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを介してブラウザーを起動し、各手順を実行して結果を報告します。Issue に記載された受け入れ条件と照らして要約を確認します。期待どおりでなければ、追加で質問するか、PR を作成する前にコードの修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に起動してください。Copilot が Playwright MCP サーバーを初めて使うときにブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動くことを確認できたので、チームがレビューできるようプル リクエスト (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **ソース管理**パネルを開き、Copilot が加えた変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![変更内容が表示されたソース管理パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **公開**を選択して、ブランチをリポジトリにプッシュします。

## プル リクエストを作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、プル リクエストを作成する方法はいくつかあります。ここでは GitHub Copilot を使い、関連する Issue を見つけて関連付けた PR を作成します。

1. Copilot Chat パネルを開き、**新しいチャット**を選択して新しいセッションを開始します。
2. エージェント ドロップダウンで **Agent** を選択し、Copilot が GitHub ツールを使えるようにします。
3. 次のプロンプトを送信して PR を作成します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **続行**を選択し、Copilot が情報の取得や操作を実行できるようにします。GitHub ツールを初めて使うときに認証を求められる場合があります。表示される手順に従って許可します。
5. Copilot が Issue を検索し、適切な Issue を見つけて PR を作成することを確認します。
6. Copilot が表示したリンクから PR をレビューしますが、まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する方法を学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーで絞り込み機能を手動でテストするために使いました。
- ブランチを公開し、絞り込み作業のプル リクエストを作成しました。

MCP サーバーを使って機能を**テスト**しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティの確認など、特定のタスクを効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
