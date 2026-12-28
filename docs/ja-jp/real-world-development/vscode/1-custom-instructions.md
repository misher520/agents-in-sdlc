---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に背景情報を知らせる必要がある場合は、そのコンテキストを参照できるようにします。Copilot に特定のコンテキストを共有する方法はいくつかあります。重要な方法の 1 つが[命令ファイル][instruction-files]です。命令ファイルを使って、コード生成の指針を提供します。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスを対象とする命令ファイルを通して、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように適用されるかを確認します。
- 現在の命令を使って、絞り込み機能の最初のデータ スライス (発行元ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトをもう一度送り、生成されたコードが新しい標準に従う様子を確認します。
- 命令の変更と絞り込みのデータ スライスを `main` にコミットし、次の演習で Copilot が更新された指針を使えるようにします。

> [!CAUTION]
> 生成されたコードが指定した標準の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、出力の各文字を一致させるのではなく、命令を更新した後に動作がどう変わるかを確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データ レイヤーには常にユニット テストを追加します。
- UI はダーク モードにし、現代的な印象にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使い、Copilot がこれらの方針に沿ってタスクを実行できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝えるためのコンテキストと設定を指定できます。コーディング規約、ライブラリ、コメントのスタイルなどを指定して、より適切な提案やコード スニペットを生成できます。リポジトリ全体、または特定の種類のファイルを対象に命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の命令ファイルです。Copilot に送信するチャットや CLI リクエストの多くに関係するプロジェクト全体の情報を記述します。たとえば、技術スタック、作成するものの概要、ベスト プラクティス、全体に適用する指針などです。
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

このリポジトリに含まれる命令ファイルを確認します。中核となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションにある、プロジェクトの概要を確認します。これらの命令は Copilot とのすべてのやり取りに適用されます。**Code standards** にある **GitHub Actions Workflows** の指針も確認してください。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データ レイヤー、テストなどの命令を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob は、命令を適用するファイルをリポジトリ ルートからの相対パスで指定します。たとえば、`**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するときの指針を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて最後までスクロールします。他の命令ファイル (たとえば `unit-tests.instructions.md`) や既存のプロジェクト ファイルへのリンクを確認します。命令を再利用できる小さなファイルに分け、生成コードの参考例を Copilot に示せます (パスはリポジトリ ルートではなく、命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはまだありません。次の手順で、TSDoc コメントとファイル ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ここでは、一般的なベスト プラクティスに沿って変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **新しいチャット**を選び、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令ファイルを使ってプロンプトを送ります。後で命令を更新し、同じプロンプトを再送して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを使えるようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を Copilot に示します。
3. Chat ビュー下部のエージェント ドロップダウンで **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査して変更を適用します。多くの場合、ヘルパーとテストのファイルを更新します。
6. 提案されたヘルパーが、データベース クライアント `db` を最初の引数に取り、発行元の型付き配列を返す型付き関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約に沿ったものです。
7. 提案されたコードに TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**含まれていない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメント コメントを追加することがあります。その場合も問題ありません。命令の更新後に動作が一貫して改善することが、この演習の目的です。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に提供します。コーディング標準を記録して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在のコーディング標準が記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に、ファイル ヘッダーと TSDoc のドキュメント コメントを追加する次の Markdown を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリ レベルの `.github/copilot-instructions.md` に作成して全体に適用することも、言語、ファイルの種類、タスクを対象とする `*.instructions.md` として作成することもできます。コード コメントのルールのようにプロジェクト全体に適用する標準は、リポジトリ レベルのファイルに記載します。

## プロンプトを再送して違いを確認する

1. Copilot Chat に戻り、**新しいチャット**を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` をもう一度選択し、Copilot が適切なファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが付いていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot を導き、次の演習で使う実際のコードに適用できました。

## 命令をコミットしてブランチをプッシュする

命令ファイルも他のアセットと同様に、ソース管理で管理します。命令の変更とヘルパーの基礎コードをコミットして、リポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドを実行し、命令の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、命令の更新とヘルパーの基礎コードに Copilot が加えたファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチをプッシュしたので、バックログにあるドキュメント標準の Issue を関連付けてプル リクエストを作成します。手動でも作成できますが、すでにプロジェクトに接続されている GitHub ツールを使って Copilot に依頼します。Issue を見つけ、Issue をクローズする PR を作成してから、PR をマージするようプロンプトで依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、この演習が初めてです。プロジェクト テンプレートには GitHub のツールが設定されています。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められる場合があります。表示される手順に従って許可します。後の演習で、この接続に使う Model Context Protocol について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 命令ファイルの更新と、新しい発行元ヘルパーの基礎コードの両方を説明する PR を現在のブランチから作成するよう、Copilot に依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. GitHub の操作を許可するプロンプトが表示されたら、コマンドを確認し、適切な場合は **許可**を選択します。
6. PR が作成されたら、Copilot に PR をマージし、ブランチを `main` に戻すように依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作やシェル コマンドを許可するプロンプトが表示されたら、内容を確認し、適切な場合は **許可**を選択します。

GitHub Copilot を使ってプル リクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- コード生成用のプロンプトを送信し、既存の命令で Copilot が生成する内容を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。
- 同じプロンプトを再送し、提案されたコードが新しい標準に従う様子を確認しました。
- 次の演習で利用できるよう、命令の更新とヘルパーの基礎コードをコミットし、`main` に反映しました。

次は[エージェント モード][next-lesson]で、コードベースを横断する新機能を Copilot に追加してもらい、命令を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
