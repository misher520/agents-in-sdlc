---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメント標準を追加して、絞り込みのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進める必要がある場合、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]には、作成するコードだけでなく、その構造も記述できます。絞り込み機能を作成したので、Copilot が使った命令を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの命令ファイルとパスを対象とする命令ファイルが、エージェントにどのように適用されるかを確認します。
- コーディング標準に従うよう、命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を記述する TSDoc/JSDoc を追加します。該当する場合は、注入可能な `db` 引数も記載します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連するコードを変更したときはコメントも最新の状態にします。
- 既存のフォーマットと lint の指針を維持します。

命令ファイルを使って、Copilot がこれらの方針に沿ってタスクを実行できるようにします。

## 命令ファイル

カスタム命令は、Copilot がコーディングのスタイルや要件を理解し、より適切な提案やコード スニペットを生成するためのコンテキストと設定を提供します。推奨するコーディング規約、ライブラリ、コメントのスタイルなどを指定できます。リポジトリ全体、または特定の種類のファイルを対象に命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の命令ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、言語、ファイルの種類、タスクなど、特定の対象に適用するガイドラインです。

> [!NOTE]
> その他の命令形式とサポート状況は、環境によって異なります。特定の形式を前提にする前に、[カスタム命令のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令ファイルを確認する

スターター プロジェクトに含まれる命令ファイルを確認し、変更前の状態を把握します。

1. Codespace に戻ります。
2. Codespaces エディター (ターミナルではありません) で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング指針を確認します。この命令は、リポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、命令を適用するファイルを示す glob が設定されています。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存のプロジェクト ファイルへのリンクを確認します。大きな命令セットを再利用可能な小さなファイルに分割し、Copilot に参照例を示せます。

## チームの方針に合わせて命令ファイルを更新する

命令ファイルはよくできていますが、追加で必要なルールがあります。TypeScript に新しいコードを生成するとき、TSDoc コメントを追加するように `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** セクションを見つけます。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。更新を保存したら、フィルタリングの会話を終了して再開し、機能のコンテキストを保ったまま新しい指針を読み込みます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートにある `game-filters-cli` ブランチから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトを送信して、更新した指針を適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正しく説明していることを確かめます。

## まとめと次のステップ

Copilot CLI が命令ファイルからコンテキストを取得する方法を確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの命令とパスを対象にする命令ファイルがエージェントに適用される方法を確認しました。
- 命令ファイルを更新して、コーディング標準に従うようにしました。
- 命令ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
