---
title: "演習 1 - カスタム命令 (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に背景情報を知らせる必要がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使って指針を提供すると、Copilot は何を行うだけでなく、どのように行うかも理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスを対象とする命令ファイルを通して、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように適用されるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のコースとは異なり、ここでは変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期に作業するため、リアルタイムの比較が難しいからです。このコースの後半で cloud agent が作成したプル リクエストをレビューするときに、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データ レイヤーには常にユニット テストを追加します。
- UI はダーク モードにし、現代的な印象にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使い、Copilot がこれらの方針に沿って作業できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝えるためのコンテキストと設定を指定できます。コーディング規約、ライブラリ、コメントのスタイルなどを指定して、より適切な提案やコード スニペットを生成できます。リポジトリ全体、または特定の種類のファイルを対象に命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の命令ファイルです。Copilot に送信するチャットや CLI リクエストの多くに関係する、プロジェクト全体の情報を記述します。たとえば、技術スタック、作成するものの概要、ベスト プラクティス、全体に適用する指針などです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に適用できます。TypeScript や Astro などの言語や、UI コンポーネントやユニット テストの作成などのタスクに関するガイドラインを指定できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令ファイルと、`applyTo` frontmatter を含む `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、他の標準に基づく命令ファイルにも対応しています。詳しくは[カスタム命令のサポート リファレンス][custom-instructions-support]を参照してください。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルを作成する方法の詳細は、このワークショップの対象外です。サンプル プロジェクトのファイルを参考に、次の方針で整理できます。

- `copilot-instructions.md` には、作成するもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト全体に関係する指針を記述します。
- `*.instructions.md` ファイルには、ユニット テスト、Astro コンポーネント、データ レイヤーなど、特定のファイル形式やタスクに関する指針を記述します。
- 自然な言葉で明確に指示します。コードの望ましい例と望ましくない例も示します。

命令ファイルの作り方は 1 つではありません。AI の使い方と同じように、試しながらプロジェクトに適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した命令ファイルを整備してください。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク用のファイルがあります。
>
> Copilot に命令ファイルを作成してもらうこともできます。環境ごとに手順が異なります (たとえば、VS Code の **チャットを構成 → エージェントの指示を生成**、Copilot CLI の `/init`)。必要な場合は、このコースで各環境の手順を説明します。
>
> テンプレートやひな形を探している場合は、命令ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、中核となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルが含まれています。エディターまたは GitHub Web UI で、これらのファイルを開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションにある、プロジェクトの概要を確認します。これらの命令は、Copilot とのすべてのやり取りに適用されます。**Code standards** にある **GitHub Actions Workflows** の指針も確認してください。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データ レイヤー、テストなどの命令を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob は、命令を適用するファイルをリポジトリ ルートからの相対パスで指定します。たとえば、`**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するときの指針を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて最後までスクロールします。他の命令ファイル (たとえば `unit-tests.instructions.md`) や既存のプロジェクト ファイルへのリンクを確認します。命令を再利用できる小さなファイルに分け、生成コードの参考例を Copilot に示せます (パスはリポジトリ ルートではなく、命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはまだありません。次の手順で、TSDoc コメントとファイル ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で編集するのは、リポジトリ全体に適用するルールです。コードに TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーを追加するように指定します。後の演習で Issue を割り当てるとき、cloud agent はこのルールに従います。

編集する前に、新しいブランチを作成します。次の演習で Issue が対象とするブランチから cloud agent が命令を読み込めるよう、命令の変更も `main` にマージします。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に提供します。コーディング標準を記録して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここには現在のコーディング標準が記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に、ファイル ヘッダーと TSDoc のドキュメント コメントを追加する次の Markdown を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリ レベルの `.github/copilot-instructions.md` に作成して全体に適用することも、言語、ファイルの種類、タスクを対象とする `*.instructions.md` として作成することもできます。コード コメントのルールのようにプロジェクト全体に適用する標準は、リポジトリ レベルのファイルに記載します。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は、Issue が対象とするブランチの命令ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent に新しい命令を読み込ませるには、命令の変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。次の演習で Issue を割り当てるとき、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップでは、`main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接コミットできます。ここでは実際のプロジェクトに近い進め方を示すため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。このコースの後半で、cloud agent が生成するプル リクエストをレビューするときに、この標準が適用されているか確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
