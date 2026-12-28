---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを調べ、登録済みの絞り込み Issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- 絞り込みの Issue から始め、Plan モードで方針を決め、Autopilot モードで実装して、Interactive モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証根拠を評価しました。
- 絞り込みの変更全体をレビューし、Agent Merge による絞り込み PR のマージを許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュ コマンドを確認しました。

## リリースした内容

このワークショップには、更新した `main` ブランチから作成した、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と評価がない状態を、ゲーム カードに明示して表示します。
2. **絞り込みと品質ワークフロー:** 絞り込み機能を実装し、命令を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

絞り込みの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルは、新しい形式でレポートするユニット テスト、lint、型チェックを実行します。QA は PR 作成前に、要件とテスト カバレッジのレビューをそれらの結果と組み合わせます。

テストを追加するのは、実際にカバレッジが不足している場合です。QA が追加のテストは不要と判断する場合もあります。マージを承認する前にコードと根拠をレビューし、変更後は影響を受ける検証結果を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールが、作業内容を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。命令は標準を定め、スキルは繰り返し実行するタスクを説明し、カスタム エージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。**Plan** では実装前に方針を検討し、**Interactive** では範囲を絞った変更を対話しながら進め、**Autopilot** では範囲が明確なタスクを任せます。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、結果が大きく変わります。

## さらに試す

中心的なワークフローを一通り学びました。次の CLI 機能も試してみましょう。

- `/review` は、コード レビュー エージェントに変更の分析を依頼します。
- `/rubber-duck` は、問題について話し合い、別の視点から考えるのに役立ちます。
- `/fleet` は、独立したサブタスクを並列に調整します。
- `/worktree` は、別のタスクを独立した環境に分離します。
- `/delegate` は、タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールを使い続けることが、上達への近道です。実運用のコード、趣味のコード、作ろうと思いながら何年も手を付けられなかった小さなアプリなどで試してみましょう。学んだことをチームと共有し、チームの経験からも学びます。ドキュメントの確認も忘れないでください。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
