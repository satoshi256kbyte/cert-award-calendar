# Data Model: IT資格と賞のカレンダー(MVP)

データは、S3の `snapshot.json` 1つに入れる。形はzodで定め、JSON Schemaを生成して検査する。

## Snapshot

| 項目 | 型 | 説明 |
| --- | --- | --- |
| `schemaVersion` | 整数 | 形の版 |
| `runId` | 文字列 | 書き込んだ収集の実行ID |
| `modelId` | 文字列 | AIのモデルID |
| `promptVersion` | 文字列 | 指示文の版 |
| `generatedAt` | 文字列 | 書き込んだ日時(ISO 8601、`+09:00`) |
| `events` | Event[] | 予定 |
| `state` | State | 収集の状態。利用者向けのAPIには出さない |

## Event

| 項目 | 型 | 説明 |
| --- | --- | --- |
| `id` | 文字列 | ベンダー、種類、年度、`nameOriginal` を正規化した値から作る。AIの訳(`name`)は使わない |
| `name` | 文字列 | 日本語の名前(年度を含む) |
| `nameOriginal` | 文字列 | 原文の名前 |
| `kind` | EventKind | 下の14種類 |
| `vendor` | 文字列 | ベンダー |
| `date` | 文字列 | `YYYY-MM-DD`。月の精度は月初日 |
| `precision` | `day` または `month` | 日付の精度 |
| `confirmed` | 真偽 | 確定か未確定か |
| `sources` | Source[] | 1件以上。出典のURLと根拠の文の組 |
| `firstSeen` | 日付 | 最初に見つけた日 |
| `lastConfirmed` | 日付 | 最後に確かめた日 |
| `dateChanges` | DateChange[] | 日付が変わった記録(前、後、日時) |

- `id` に `name` を使わないのは、AIの訳が収集のたびに変わりうるためである。変わると、重複と日付変更の検知漏れが起きる。
- 時刻は持たない(FR-014)。
- `sources` が空の予定は保存しない(FR-013、SC-001)。
- 出典の `url` は `https` で、その情報源に許したドメインのものだけとする。

### EventKind(14種類)

`exam`、`registration_start`、`registration_end`、`result_announcement`、`award_criteria_announcement`、
`award_application_start`、`award_application_deadline`、`award_winner_announcement`、`exam_version_switch`、
`beta_exam`、`exam_retirement`、`new_launch`、`campaign_start`、`campaign_end`

### Source(出典)

| 項目 | 型 | 説明 |
| --- | --- | --- |
| `sourceId` | 文字列 | 情報源のID |
| `url` | 文字列 | 出典のURL |
| `evidence` | 文字列 | 根拠の文。原文のまま |
| `fetchedAt` | 文字列 | 取得した日時 |

## State

| 項目 | 型 | 説明 |
| --- | --- | --- |
| `sources` | SourceState[] | 情報源ごとの状態 |
| `carryOver` | CarryOver[] | 持ち越しの一覧 |
| `costLedger` | CostEntry[] | 日ごとの費用の見積もり(日本時間の暦日) |
| `issues` | IssueRecord[] | 作ったIssueの記録(重複と上限の管理) |

### SourceState

`sourceId`、`lastRunId`、`lastSuccessAt`、`contentHash`(動く部分を除いた本文の要約値)、
`seenItems`(フィードで読んだ項目の記録)、`consecutiveErrors`、`lastChangedAt`、`lastEventCount`、`anomaly`

### CarryOver

`sourceId`、`consecutiveCarryOvers`、`reason`(`budget` または `failure`)。次の回は、この一覧を先に読む。

### CostEntry

`date`、`estimatedUsd`、`inputTokens`、`outputTokens`、`runtimeSeconds`

### IssueRecord

`sourceId`、`anomalyKind`、`issueNumber`、`createdAt`、`count`。同じ `sourceId` と `anomalyKind` の組は重ねて作らない。
重複の確認は、ラベルと一覧の取得でも行う(契約は [issues.md](./contracts/issues.md))。

## 検証の規則(書き込む前)

1. 形がJSON Schemaに合う。
2. 必須の項目が欠けていない。
3. 件数が、前の版の半分以下に減っていない。
4. 予定ごとに、根拠の文が取得した原文に含まれる(FR-012)。
5. 日付の書き方が根拠の文に含まれる。月の精度は、年と月の書き方が含まれる。
6. 日付が1年より前の予定は、書き込むときに消す(FR-003)。

通らない場合は、書かずに異常として知らせる。

## 状態の遷移(情報源)

```text
idle → fetched(変わった) → extracted → validated → written → idle
idle → unchanged(変わっていない) → idle
fetched / extracted → failed → carried_over(次の回に先に読む)
carried_over → 3回続く → anomaly(Issueを作る)
```

「読んだ」記録(`contentHash`、`seenItems`)は、`written` に至ったときだけ更新する(FR-011)。

## 情報源の定義(YAML)

形は [sources-yaml.md](./contracts/sources-yaml.md) に書く。
`expect_events`、`stale_days`、許すドメイン、取り方、状態をもつ。
