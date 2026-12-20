# 契約: 情報源の一覧(`sources/sources.yaml`)

形はzodで定め、JSON Schemaを生成する。CIで検査し、合わなければ失敗させる(FR-010)。

```yaml
sources:
  - id: aws-whats-new
    name: AWS What's New
    vendor: AWS
    kinds: [exam, new_launch]
    url: https://aws.amazon.com/about-aws/whats-new/recent/feed/
    allowed_domains: [aws.amazon.com]
    method: feed          # feed | page | data | browser
    status: active        # active | paused | retired
    expect_events: false  # 予定が取れるのが普通か
    stale_days: 30        # 何日変わらなければ異常か(省略時は30)
    last_reviewed: 2026-12-20
```

| 項目 | 必須 | 規則 |
| --- | --- | --- |
| `id` | はい | 英小文字、数字、ハイフン。一覧の中で重ならない |
| `url` | はい | `https` で始まり、ホストが `allowed_domains` のどれかに一致する |
| `allowed_domains` | はい | 1件以上。ホスト名の完全一致。サブドメインは `*.example.com` と明示したときだけ。ポートは443のみ。転送先も同じ条件で確かめる(FR-021) |
| `method` | はい | MVPでは `feed` だけを使う。他は将来のために形だけ定める |
| `expect_events` | はい | 真偽 |
| `stale_days` | いいえ | 1以上の整数 |

最初の10件は、`docs/sources/README.md` の「最初に取り込むRSS」とする(FR-019)。
