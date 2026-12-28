---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな変更でも、通常は複数のファイルを更新し、テストを実行する必要があります。開発者は、関連ファイルを見つけ、変更を加え、テストを実行し、問題をデバッグし、変更漏れがあれば追加で更新するという作業を繰り返します。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業するよう設計されています。開発者と同じように、まずプロジェクト構造を調査し、必要な変更を加え、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる用途の機能です。エージェント モードは IDE 内でタスクを実行し、すばやいフィードバックと対話に対応します。cloud agent はチームの開発者のように非同期で作業し、Issue とプル リクエストを介してやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを見つけ、複数のファイルを連携して変更する方法。
- GitHub Copilot Agent Mode で UI とデータ レイヤーにまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲーム一覧が増えてきたため、利用者がカテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加したので、残りのデータ レイヤー、UI、テストの作業を Copilot Agent Mode で完了します。

## Tailspin Toys Web サイトを実行する

変更する前に、Tailspin Toys Web サイトを確認して現在の機能を把握します。

この Web サイトは、開発者向けテーマのボード ゲーム クラウドファンディング プラットフォームです。ゲームを一覧表示し、その詳細を表示します。サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページでは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接クエリし、別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、インタラクティブな機能には標準 DOM API を使う小規模な Astro `<script>` を追加します。

### Web サイトを起動する

単一 Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. 前の演習の後に `main` に戻っている Codespace を開きます。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルを開きます。
3. 絞り込み作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの起動後、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くかどうかを尋ねるダイアログ ボックスが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost の URL を選ぶと、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。Codespace で実行している Web サーバーに接続するためのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、現在の機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: タイトル、画像、説明が付いたボード ゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、そのゲームのタイトル、説明、発行元、カテゴリなどの情報を含む詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **新しいチャット**を選び、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

Web サイトの初期実装は動作していますが、新しい機能を追加します。まずバックログを確認しましょう。テンプレートからプロジェクトを作成したときに Issue のバックログも自動で用意されています。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンで **Agent** を選択します。**Agent** は複数ファイルの変更を計画して実装し、ターミナル コマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用できるモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、受講者間で比較的近い体験になるよう説明に含めています。LLM は確率的に動作するため、説明と異なる提案が生成されることがあります。これは正常で、想定される動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **続行**を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって有用かどうかに基づいて、項目を優先順位付けしたことも確認できます。

## 命令ファイルを確認する

Copilot にコードを生成してもらう前に、作業のコンテキストとして渡す命令ファイルを確認します。Web サイトへの機能追加の方法を説明する [UI 命令ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全体的な指針を確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル形式に応じた命令へのリンク。

> [!TIP]
> 命令ファイルから他の命令ファイルとプロジェクト内のファイルを参照できます。パスは命令ファイルからの相対パスです。これにより、指針を再利用したり、大きな指針を小さく分割したり、Copilot に参考例やひな形を示したりできます。

## 絞り込み機能を実装する

絞り込みを実装するには、少なくとも 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) に残りの絞り込みロジックを追加または調整する。
- 絞り込み動作に関するテストを追加または更新する。
- ゲーム一覧ページに絞り込み UI を追加する。

さらに、コードベースにマージする前にテストを実行し、すべて成功する必要があります。Copilot Agent Mode にこの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**新しいチャット**を選んで新しい会話を開始します。
2. **コンテキストの追加**、**命令**、**ui** の順に選択し、命令ファイルを追加します。

   ![UI 命令ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue の要件に基づいて、次のプロンプトで機能の実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、必要な機能に関連するファイルを見つけます。データ レイヤーのヘルパー、UI、テストを探し、ファイルの変更とテストの実行を開始する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストの実行など複数のタスクを行います。タスクとコードベースの複雑さによって数分かかる場合があります。作業中に、コード エディターに **保持**と**元に戻す**のボタンが表示されることがあります。Copilot の作業が完了すると、すべての変更に対してボタンが表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**続行**を選択してテストを実行します。

   ![Copilot Chat ペインでテストを実行する確認を求めるダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、一部のテストが失敗したりする場合があります。Copilot は、コード生成とテストを反復し、エラーを検出しなくなるまで作業します。

   ![Copilot Agent Mode とのセッションが完了した状態を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードを確認し、問題がないかレビューします。

> [!CAUTION]
> Copilot や他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで**保持**を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使い、Tailspin Toys の Web サイトに機能を追加しました。次のことを学びました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーにまたがる新機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを見つけ、複数のファイルを連携して変更する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだことを使って、Copilot にページネーションを追加するよう依頼します。次の点を検討してください。

- 既存の命令ファイルを使うなど、ベスト プラクティスに従います。
- ページ サイズを利用者が選択できるようにするか、固定するかを検討します。
- 望む方法で実装できるよう、プロンプトに必要な指針を含めます。
- Copilot に追加の変更やコンテキストを依頼して反復する必要がある場合があります。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code の Agent モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
