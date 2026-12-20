---
description: Spec Kitの全工程を、品質ゲートを1つも飛ばさずに順番に実行する。
---

# Spec Kitの全工程

## User Input

```text
(the user will provide the argument in this conversation)
```

ユーザーが渡すのは、作りたい機能の説明である。説明がない場合は、最初に聞く。

## 守ること

- 次の工程を、この順番ですべて実行する。どの工程も飛ばさない(MUST)。
- 各工程は、`.kiro/prompts/` にある同じ名前のプロンプトを読み、その手順どおりに実行する(MUST)。
- 「承認」と書いた所では、必ず止まってユーザーの承認を待つ(MUST)。承認なしに次へ進まない。
- ユーザーが「飛ばして」と言っても、品質ゲート(clarify、checklist、analyze)は飛ばさない(MUST)。
  飛ばしたい理由を聞き、`.specify/memory/constitution.md` を変えるPRが要ることを伝える。
- 工程が失敗したら、そこで止まって報告する。失敗を無視して次へ進まない(MUST)。
- 返信は日本語で書く。

## 工程

| 順番 | 工程 | 実行するプロンプト | 終わったら |
| --- | --- | --- | --- |
| 1 | 仕様を書く | `speckit.specify` | 承認 |
| 1.5 | 仕様をレビューする | スキル `evidence-code-review`、`security-review`、`aws-well-architected-review-lite` | 指摘を反映して承認 |
| 2 | 曖昧な所を質問して仕様に反映する | `speckit.clarify` | 承認 |
| 3 | 実装の計画を立てる | `speckit.plan` | 承認 |
| 4 | 要件の品質チェックリストを作る | `speckit.checklist` | 未完了の項目が残ったら工程1〜3に戻る。残らなければ承認 |
| 5 | タスクに分ける | `speckit.tasks` | 承認 |
| 6 | 成果物の食い違いを調べる | `speckit.analyze` | CRITICALとHIGHが0件になるまで直す。0件になったら承認 |
| 7 | 実装する | `speckit.implement` | 品質ゲートを通してから報告 |

### 工程1.5の決まり

- 3つのスキルを、すべて実行する(MUST)。どれも飛ばさない。
  - `evidence-code-review`: 仕様の食い違い、抜け、テストできない要件を見る
  - `security-review`: 認証、権限、秘密情報、取り込む外部の情報の扱いを見る
  - `aws-well-architected-review-lite`: 費用、運用、信頼性、セキュリティの観点で見る
- レビューは、この会話の文脈を持たないサブエージェントで行う。対象は、`spec.md` と
  `.specify/memory/constitution.md` である。3つは同時に動かしてよい。
- レビューはファイルを変えない。指摘の反映は、メインのエージェントが `spec.md` に行う。
- 指摘ごとに、反映したか、反映しなかったかと、その理由を `checklists/requirements.md` の
  Notesに書く。事実の確認が要る指摘は、ユーザーに聞いてから決める。
- 反映したら、`speckit.specify` の品質チェック(`checklists/requirements.md`)をもう一度通す。

### 工程2の決まり

- `speckit.clarify` の質問は、1つずつユーザーに聞く。ユーザーが答えられる形(選択肢と推奨)にする。
- 質問が0件のときも、0件だったことを報告してから承認を待つ。

### 工程6の決まり

- `speckit.analyze` は読むだけの工程である。指摘を直すときは、直す工程(specify、plan、tasks)に戻って直す。
- 直したら、`speckit.analyze` をもう一度実行する。

### 工程7の決まり

- `tasks.md` の順番で進める。テストを先に書き、失敗することを確かめてから実装する。
- 次の検査を、すべて終了コードで判定して通す(MUST)。
  - リンター、フォーマッター、型検査
  - ユニットテスト、E2Eテスト
  - `cdk synth` と cdk-nag
  - markdownlint-cli2、shellcheck、actionlint、gitleaks
- 検査が1つでも失敗したら、コミットしない。
- AWSへのデプロイと、費用がかかる実行はしない。必要なときは、ユーザーの承認を待つ。

## 進み具合の報告

各工程が終わるたびに、次の表を出す。

| 工程 | 状態 |
| --- | --- |
| 1 specify | 済み・実行中・未着手 |
| 1.5 レビュー | 済み・実行中・未着手 |
| 2 clarify | 済み・実行中・未着手 |
| 3 plan | 済み・実行中・未着手 |
| 4 checklist | 済み・実行中・未着手 |
| 5 tasks | 済み・実行中・未着手 |
| 6 analyze | 済み・実行中・未着手 |
| 7 implement | 済み・実行中・未着手 |
