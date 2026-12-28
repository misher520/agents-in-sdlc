---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot を使いました。コードにドキュメントを追加し、デザイン チームが反復して改善できる関連ゲーム機能を作成し、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装するよう依頼しました。生成されたコードを確認し、必要に応じて Copilot にフィードバックを送って改善しましょう。

### シナリオ

何度も説明したように、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。そこで、GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認し、チームの他のメンバーにレビューを依頼する前に必要な改善を行います。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つセキュリティ制約が設けられています。

- Copilot はリポジトリへの読み取りアクセス権を持ち、書き込みアクセスは作業用ブランチに限られます。
- cloud agent は GitHub Actions 内で、作業に使う一時的な環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- 既定では、[外部リソースへのアクセス][agent-firewall]が制限されています。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が生成した、コードにドキュメントを追加するプル リクエスト (PR) を確認します。github.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認するときに、GitHub Copilot がファイアウォールによってブロックされたという警告が表示されることがあります。Copilot は既定で、外部 MCP サーバーへの呼び出しなど、外部リソースへのアクセスが制限されているため、これは**想定された動作**です。必要であれば、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. 新しいブラウザー タブで github.com のリポジトリに戻ります。
2. **プル リクエスト**を選択して一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いたプル リクエストを開きます。

> [!NOTE]
> Copilot がまだタスクを実行している場合、プル リクエストには **[WIP]** が付いています。その場合は、Copilot が作業を終えるまで待ちます。数分かかることがあるので、休憩したり、ここまで学んだことを振り返ったりしてください。

4. プル リクエストが準備できたら、**変更されたファイル**タブを選択して変更を確認します。

    ![「変更されたファイル」タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc のドキュメント コメントなど、新しく追加されたドキュメントを確認します。変更内容は実行によって異なります。

   コードを確認するときは、演習 2 の冒頭で確認したカスタム命令ファイルによって追加された TSDoc のドキュメント コメント、TypeScript の規約、ファイル ヘッダーを確認します。

6. 変更をレビューして問題がなければ、**会話**タブに戻って下へスクロールします。
7. 一部のワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は、**承認してワークフローを実行**を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. ワークフローがプル リクエストのチェック欄に追加されます。単一の Astro アプリに関するプロジェクト チェックが成功するまで待ちます。完了には数分かかることがあります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot とやり取りする方法は、受け取った提案を確認するだけではありません。チーム メンバーと同じように、PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認して、新しいセッションを開始し、対応します。実行結果は一定ではないため、定型的な依頼文はありません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc のドキュメント コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 例のいずれかを使うか、コードベースに必要なドキュメントについて別の依頼を考え、**@copilot** にメンションしてコメントを追加します。
2. **セッションを表示**を選択し、Copilot が作業する様子を確認します。Copilot が更新用の新しいセッションを開始します。
3. **プル リクエストに戻る**を選択して PR に戻ります。

    ![プル リクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プル リクエストに新しいコミットが追加されています。
5. **変更されたファイル**タブを選択して、変更をレビューします。

問題がなくなるまで Copilot との反復を続けます。完了したら、PR をドラフトからレビュー可能な状態に変更して、`main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **プル リクエスト**タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **変更されたファイル**タブを選択し、生成されたコードをレビューします。
5. 変更をレビューして問題がなければ、**会話**タブに戻って下へスクロールします。
6. 一部のワークフローが承認待ちであることを示すインジケーターを確認します。
7. ワークフローが承認待ちの場合は、**承認してワークフローを実行**を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. ワークフローがプル リクエストのチェック欄に追加されます。単一の Astro アプリに関するプロジェクト チェックが成功するまで待ちます。完了には数分かかることがあります。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動で試すこともできます。Codespace に移動し、ターミナルを開き、Copilot が作成したブランチ名 (たとえば **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。cloud agent と反復して改善することもできます。たとえば、表示する関連ゲームの数を変えたり、ファイル ヘッダーや TSDoc のコメントを追加したりできます (この Issue はカスタム命令を更新する**前**に割り当てたことを思い出してください)。前と同じように、**会話**タブでコメントすると、Copilot がコメントを確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントを使って実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から追加依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **プル リクエスト**タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付いています。作業が完了するまで待ってください。数分かかることがあります。

4. **変更されたファイル**タブを選択して、生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - モードを切り替える UI コンポーネント。
   - 利用者の設定を保持するためのローカル ストレージの使用。
   - ハイ コントラスト モードとライト モードに関する CSS やスタイルの変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)。
   - モードの切り替えを管理する JavaScript/TypeScript コード。
6. 変更をレビューして問題がなければ、**会話**タブに戻って下へスクロールします。
7. 一部のワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は、**承認してワークフローを実行**を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. ワークフローがプル リクエストのチェック欄に追加されます。単一の Astro アプリに関するプロジェクト チェックが成功するまで待ちます。完了には数分かかることがあります。
10. **省略可能:** Codespace でブランチに切り替え、アクセシビリティ機能を手動で試すこともできます。ターミナルで次のコマンドを実行し、Copilot が作成したブランチ名を `<branch-name>` に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動してブラウザーでハイ コントラスト モードとライト モードを試し、ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot の機能実装を導いたことを確認します。アクセシビリティに関する問題や改善点があれば、前の PR と同じようにコメントで **@copilot** に更新を依頼できます。

## 省略可能な演習 — 委任を続ける

cloud agent に実際のバックログ項目を任せ、その間に別の作業を進める方法を練習します。リポジトリに Issue をいくつか作成し、Copilot に割り当ててみましょう。たとえば、次のような作業を依頼できます。

- ゲーム詳細ページに支援者の関心を登録するフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のコースを完了しました。これらのレッスンでは、次のことを行いました。

- **このリポジトリに含まれるカスタム命令ファイルを確認しました。** cloud agent の出力に与える影響を後で確かめられるようにしました。
- **GitHub Copilot cloud agent に Issue を割り当てました。** 環境の準備、計画、非同期の実行を確認しました。
- **カスタム エージェントを作成して使いました。** アクセシビリティ用エージェントでハイ コントラストとライト モードを追加しました。
- **Copilot agents ページを mission control として使いました。** 処理中にアクセシビリティ セッションを監視し、方向付けました。
- **cloud agent のプル リクエストをレビューして反復しました。** `@copilot` に変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent のコースが完了しました。他のコースでも、異なる環境で関連するシナリオを学べます。

- 🖥️ **[VS Code コース](../../vscode/)** — IDE で Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI コース](../../cli/)** — Plan と Autopilot、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` を使い、ターミナルから 2 つの変更をレビューしてリリースします。

自分のリポジトリでは、次の案を試してみてください。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てます。
- 他の分野向けのカスタム エージェントを作成します。
- 別の技術スタック用に `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
