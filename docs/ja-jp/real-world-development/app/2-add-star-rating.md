---
title: "レッスン 2 - 星評価を追加する: まずは小さな改善から"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードに小さな変更を加えて、最初のプル リクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認し、クイック チャットを試しました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。小さな変更から始めます。ゲームのデータには星評価がありますが、ホーム ページのゲーム カードにはまだ表示されていません。エージェントに評価を表示してもらい、変更をレビューして、最初のプル リクエストとしてマージします。

このレッスンでは、次のことを行います。

- エージェント セッションを開始し、セッションの構成を学びます。
- エージェントにプロジェクトの小規模で対象を絞った変更を依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプル リクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードにはタイトル、カテゴリ、発行元、説明しか表示されません。まずは各カードに既存の評価を表示するようエージェントに依頼します。最初のセッションに適した、小さく自己完結した変更です。

## セッションのしくみ

**セッション**は、分離された独自の作業環境で実行するエージェントとの会話です。すべてのセッションには**専用の git worktree とブランチ**があります。これにより、あるセッションで機能を追加し、別のセッションでバグを修正するなど、変更を競合させずに複数のセッションを同時に実行できます。セッションはサイドバーでリポジトリごとにまとめて表示されます。選択すると、そのセッションに切り替えられます。

セッション内には、エージェントとの**会話**、ファイルを調査および編集するエージェントの**ツール アクティビティ**、差分付きの**変更済みファイル**一覧が表示されます。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトを調査して機能を実装します。[アプリのセットアップ][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用に新しいセッションを作成して、変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選び、次のプロンプトを使って変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app は、新しい worktree (プロジェクトの分離されたコピー) を作成して作業を開始します。その後プロジェクトを調査し、新機能に必要なファイルを探してコードを作成します。これで Copilot app を使った新機能の追加ができました。

## 差分をレビューする

AI が生成した変更は、小さなものであってもマージ前にレビューしてください。Copilot app で変更を確認します。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選ぶと、変更されたファイルと差分が表示されます。

   ![Create PR の右側にある Toggle review panel ボタンを示す GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価がある場合はその値を表示し、`starRating` が `null` の場合は "No rating yet" にフォールバックする小さなブロックが含まれます。例:

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot は、他の生成 AI ツールと同様に決定論的ではなく確率的に動作するため、コードは例と異なる場合がありますが、おおむね似た内容になります。

## 変更を確認する

ブラウザーを開く前に、エージェントの自動チェック結果をレビューします。テストが数値の `starRating` と、`null` の場合の代替表示を確認していることを確かめます。前提条件が不足していたり、チェックがスキップされていたりする場合は成功ではありません。インストールの要求は内容を確認してから承認してください。

コードを読むだけで動くと判断するのではなく、Copilot に Web サイトを開いてもらい、更新した UI を確認しましょう。アプリを起動して、ブラウザー キャンバスで開くよう依頼できます。

> [!TIP]
> キャンバスは、Copilot app 内で利用できるインタラクティブなウィジェットです。後のレッスンでカスタム キャンバスを確認して自分でも作成しますが、ここでは組み込みのブラウザー キャンバスを使います。

1. 次のプロンプトを使い、アプリを起動してブラウザー キャンバスでページを開くよう Copilot に依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価済みのゲーム カードに、5 点満点の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトで、このセッション用に起動した開発サーバーを停止するよう Copilot に依頼します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初のプル リクエストを作成してマージする

機能を作成できました。次は、新しいコードを既存のコードベースにマージするためにプル リクエスト (PR) を作成します。

1. 右上の **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選択し、画面の指示に従って認証します。
3. PR を作成する前に関連する Issue が必要だと Copilot から説明された場合は、その手順に従ってよいことを確認します。
4. Copilot が PR の作成を開始します。
5. チャットのすぐ上にある **PR** バブルを選択して、レビューペインで PR を開きます。必要に応じてここで内容をレビューします。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースできました。次のことを行いました。

- エージェント セッションを開始し、セッションの構成を学びました。
- エージェントにゲーム カードの小規模で対象を絞った変更を依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成してチェックをレビューし、明示的にマージしました。

次は、[絞り込みの Issue から始め、Plan モードと Autopilot モードを使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプル リクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
