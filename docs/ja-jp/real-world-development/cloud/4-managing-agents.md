---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習で、ユーザー エクスペリエンスの改善や機能追加に関する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進行状況を監視することも重要です。

cloud agent に割り当てたタスクを管理するツールは多数あります。GitHub.com の[エージェント ページ][agents-page]では、オープンなプル リクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりすることもできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼して、作業を方向付けます。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているので、ライト モードも同じ変更に含めることにしました。エージェントの作業を方向付け、ハイ コントラストに加えてライト モードも追加します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインに表示されるタスクの一覧を確認します。割り当てたタスクには、次のものが含まれます。
   - コードベースのドキュメントの更新。
   - ゲームを変更する API の生成。
   - Web サイトへのハイ コントラスト モードの追加。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような内容が表示されます。
   - リポジトリのチェックアウト。
   - Copilot が作業する環境の作成。
   - MCP サーバーのセットアップ。
   - 割り当てられたタスクを完了するために実施したさまざまな操作。

> [!NOTE]
> 表示される操作は、Copilot の進行状況や採用した方法によって異なります。

4. 右側の PR ペインも確認します。ここでは、PR と変更されたファイルを確認できます。

## cloud agent の作業に追加の指示を送る

実行中のタスクを確認したので、ハイ コントラスト モードの作業を進めている Copilot にライト モードの追加も依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。正確なタイトルは、Copilot が付けた名前と作業の状態によって異なります。

    ![mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Copilot の作業中にアクティブなセッションを誘導する**ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

    ![Copilot agents ページで「Copilot の作業中にアクティブなセッションを誘導する」ダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で処理していたステップが終わると、新しい依頼を取り入れて作業を続けます。

これにも数分かかります。その間に、ここまで学んだ内容を振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視し、方向付けるための中心的な場所である Copilot agents ページを確認しました。この mission control では、実行中および完了済みのタスクを追跡し、作業内容を確認し、進行中のタスクに追加の指示を送って範囲や方針を調整できます。

このレッスンでは、次のことを行いました。

- mission control と agents ページで cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能の作業を続けている間に、Copilot が作成した[プル リクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
