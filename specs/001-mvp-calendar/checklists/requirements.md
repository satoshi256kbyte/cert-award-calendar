# Specification Quality Checklist: IT資格と賞のカレンダー(MVP)

**Purpose**: Validate specification completeness and quality before proceeding to planning

**Created**: 2026-12-20

**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- FR-002(ログインの方法)とFR-019(MVPで扱う情報源の範囲)は、2026-12-20のユーザーの回答で解消した。

### 仕様のレビュー(2026-12-20)

evidence-code-review(E)、security-review(S)、aws-well-architected-review-lite(W)の指摘への対応。

| 指摘 | 対応 |
| --- | --- |
| 登録のメール確認、ドメインの判定、退職者の扱い(E1、S1、W5) | 反映。招待制、ドメインの完全一致、MFA必須、パスワードの決まり、無効化(FR-002)。ユーザーの回答による |
| 費用の測り方、1日の境界、上限の超過(E2、S6、W1) | 反映。見積もりの式、呼ぶ前の確かめ、上限、日本時間の暦日(FR-015、SC-005) |
| 日付の照合と時刻帯の変換の順(E3) | 反映(FR-012、Edge Cases) |
| 同じ予定のまとめ方と出典(E4、W9) | 反映(Edge Cases、予定) |
| 頻度とSC-003(E5、W10) | 反映。MVPは全件を毎日(FR-009)。情報源から頻度を外した |
| 異常のしきい値(E6、W10) | 反映(FR-016、US5) |
| YAMLとJSON Schema(E7) | 反映(FR-010) |
| 変わったかの判定(E8、W7) | 反映(FR-011) |
| 未認証の窓口(E9、S8) | 反映(FR-001、US1) |
| SC-002とSC-004の測り方(E10、W14) | 反映 |
| 日付の範囲、候補、版のシナリオ(E11) | 反映(US3、US5) |
| 中止の扱い(E12) | 反映。MVPでは扱わないと前提に書いた |
| ログインを求めるページ(E13) | 反映(FR-016、Edge Cases) |
| プロンプトインジェクションと根拠の文(S2、W6) | 反映(FR-012、FR-020、US2) |
| 公開Issueの中身と資格情報(S3、W11) | 反映(FR-016a)。候補は、ユーザーの回答で公開Issueにした。URLはリンクにしない(FR-017) |
| 画面での表示(S4、W6) | 反映(FR-004) |
| 取得先の制限(S5) | 反映(FR-021) |
| 日付の上書きの記録(S7) | 反映(FR-016、Edge Cases) |
| 失敗時の持ち越しと再実行(W2) | 反映(FR-011、FR-009、US2) |
| 版と戻し方(W3) | 反映(FR-018) |
| 収集そのものの停止(W4) | 反映。知らせ先は、ユーザーの回答で公開Issue(FR-016) |
| 収集の記録の項目(W8) | 反映(収集の記録) |
| 応答の大きさ(W12)、日本語の部分一致の方式(W13)、保持期間とタグ(W15) | 計画(plan)で決める。仕様には方式を書かない |
| メール(SNS)での通知(W4) | 見送り。知らせ先はIssueに決まった |
| AWS BudgetsとCost Anomaly Detection(W表2) | 見送り。利用者の方針でBudgetsは使わない |
| パイプラインの自己更新が「未決」と「決定」で食い違う(W補足) | 仕様の外。`docs/01-product-and-stack-draft.md` を別に直す |

### 2回目の見直し(2026-12-20)

| 点 | 対応 |
| --- | --- |
| A 日付の精度 | 反映。月の精度と未確定の印を持つ。時刻は持たない(FR-003、FR-004、FR-006、FR-012、FR-014、Edge Cases) |
| B 異常の基準 | 反映。`expect_events` と `stale_days` を情報源ごとに持つ(FR-010、FR-016、FR-019、US5) |
| C 運用する人 | 反映。少人数、管理画面なし、コマンドで招待と無効化(FR-002、前提) |
| D 年度の同一判定 | 反映。名前に年度を含め、年度が違えば別の予定(Edge Cases、予定) |
| 受け入れシナリオの抜け(FR-002のMFAとロック、FR-021、FR-022) | MFAとロックはUS1のシナリオ7〜9に追加。FR-021、FR-022は要件の中に確かめ方を書いた |

### checklistを受けた見直し(2026-12-20)

`security.md`、`pipeline.md`、`ux.md` の64項目を見て、`spec.md` の要件を直した。
数字を決めた箇所は、レビューする人が変えてよい初期値である。チェックの印は付けていない。

| 項目 | 対応 |
| --- | --- |
| security CHK001-007 | FR-002: 認証基盤の標準の一時停止に従う、TOTP、端末紛失はコマンド、招待7日、ログインは最長12時間、無効化後1時間以内にAPIが止まる。US1にシナリオ7〜9 |
| security CHK004 | FR-002: 直接の作成にもドメインの確認を働かせる。無理なら毎日の検査で異常として知らせる(FR-016) |
| security CHK008-011 | FR-001: 返す範囲を限る、401の本文は固定。FR-004: リンクの条件。FR-021: ホスト名の完全一致、443のみ |
| security CHK012-015 | FR-021: 内部アドレスの範囲と取得の上限(1MB、30秒、転送3回)。FR-020: AIに道具を持たせない。US2シナリオ7の確かめ方 |
| security CHK016-020 | FR-016a、FR-017: 候補のIssueを例外にして書く内容を決めた、上限10件、資格情報は年1回入れ替え。ログと暗号化は計画で決める |
| pipeline CHK001-005 | FR-009、FR-011: 収集の成功の定義、2時間の上限、2つ目は始めない、フィードの更新の判定、除く対象 |
| pipeline CHK006-011 | FR-012、Edge Cases、FR-018: 許す違い、月の精度の書き方、回ごとの予定、同じ予定の基準、食い違いの優先、件数の比べ方 |
| pipeline CHK012-016 | FR-015、FR-016: 最大の費用の式、単価は翌日から、持ち越しの順番と数え方。見積もりと請求の差は計画で決める |
| pipeline CHK017-023 | FR-016、FR-018、FR-019: Issueが閉じた後、日付の変更も知らせる、戻した後の挙動、10件の値の決め方 |
| ux CHK001-007 | FR-003、FR-004: 同じ日の並び、日付の4つの書き方、一覧と詳細の項目、出典の順、日付の変更の印、読み込みの表示(FR-023) |
| ux CHK008-012 | FR-006、FR-007: 選択肢の出どころ、条件の組み合わせ、検索の条件と並び、範囲と過去の関係 |
| ux CHK013-021 | FR-008、FR-022、FR-023: カレンダーの1日3件、月の精度の欄、条件の引き継ぎ、375pxの基準、アクセシビリティ、ブラウザ、ログアウト |

次は計画で決める: 見積もりと請求の差の許容、SC-002の結果の残し方、SC-004の測る条件、ログの内容、暗号化。

- Items marked incomplete require spec updates before `/speckit.clarify` or `/speckit.plan`
