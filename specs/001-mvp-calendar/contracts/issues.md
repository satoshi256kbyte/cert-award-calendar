# 契約: 運用する人への知らせ(GitHubのIssue)

公開リポジトリに作るため、書く内容を固定する(FR-016a、FR-017)。

## 書く項目(これだけ)

| 項目 | 例 |
| --- | --- |
| 情報源のID | `aws-whats-new` |
| 異常の種類 | `http_error` `soft_404` `format_changed` `login_required` `too_large` `stale` `no_events` `carry_over` `pipeline_stalled` `date_moved` `validation_failed` |
| 回数 | `3` |
| 日時 | `2026-12-20T03:00:00+09:00` |

## 書かない内容

AIが作った文、外部のページの文やURL、メンション。

## 情報源の候補(FR-017)

- 上の「書かない内容」の例外とする(FR-017)。次の2つだけを書く。
  - 候補のURL。コードブロックに入れ、リンクにしない。
  - 根拠の文。検証を通した原文のままの文とし、AIが作った要約は書かない。
- メンションは入れない。
- 件名は固定の形にする(例: `[source-candidate] <情報源のID>`)。

## 作り方

- ラベル: `ops-alert`、`source-candidate`。同じ情報源IDと異常の種類で、開いているIssueがあれば作らない。
- 1日に作る数の上限は、設定で持つ(実装時に決める。初期値は10)。候補の知らせもこの数に含める。
- 資格情報は、GitHub Appの秘密鍵(Secrets Manager)。権限は、このリポジトリのIssuesの読み書きだけ。
