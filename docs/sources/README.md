# 情報源の一覧(2026-12-19 調査)

詳細は分野ごとのファイルにある。

| ファイル | 範囲 |
| --- | --- |
| `aws.md` | AWS認定、Microcredentials、キャンペーン、日本の表彰(AWS JAPAN APN ブログ)、Community Builders、Heroes |
| `gcp.md` | Google Cloud認定、Google Workspace、公式ブログ、Partner Top Engineer、Partner Awards、GDE |
| `microsoft.md` | Microsoft認定、Applied Skills、GitHub認定、Cloud Skills Challenge、MVP、GitHub Stars、Partner of the Year |
| `national.md` | IPA、JDLA(G検定、E資格)、LPI-Japan(LinuC、OSS-DB、HTML5)、LPI、CompTIA、統計検定、DS検定、Python、生成AIパスポート、ITIL、PMI |
| `others.md` | Oracle、Salesforce、CNCF、Linux Foundation、HashiCorp、Databricks、Snowflake、Cisco、Red Hat、Datadog、Okta、SORACOM、コミュニティ表彰、未踏、セキュリティ・キャンプ、SECCON、情報処理学会 |

## 最初に取り込むRSS(AIを動かさず変更を検知できる)

| 分野 | RSS |
| --- | --- |
| AWSの日本の表彰 | https://aws.amazon.com/jp/blogs/psa/category/apn_japan_tips/feed/ |
| AWSの企業表彰 | https://aws.amazon.com/jp/blogs/psa/category/aws-partner-network/award/feed/ |
| AWS認定の更新・新設・ベータ | https://aws.amazon.com/blogs/training-and-certification/feed/ |
| Google Cloud 日本語ブログ全体 | https://cloudblog.withgoogle.com/ja/rss/ |
| Microsoft認定の更新・終了・ベータ | https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=skills-hub-blog |
| GitHub(認定を含む) | https://github.blog/changelog/feed/ |
| IPA | https://www.ipa.go.jp/about/newsonly-rss.rdf |
| JDLA | https://www.jdla.org/feed/ |
| LinuC | https://linuc.org/feed/ |
| CNCF | https://www.cncf.io/blog/feed/ |

## RSS以外で差分を見るページ

| 分野 | ページ |
| --- | --- |
| Microsoft認定の一覧(JSON) | https://learn.microsoft.com/api/catalog/?type=certifications |
| Microsoft認定の終了 | https://learn.microsoft.com/ja-jp/credentials/support/credential-retirement |
| Google Cloud認定の一覧 | https://cloud.google.com/learn/certification?hl=ja |
| IPA試験のトップ | https://www.ipa.go.jp/shiken/ |
| G検定の年間日程 | https://www.jdla.org/certificate/general/ |

## 取り込みが難しいもの

- JavaScriptで描かれる: AWS Skill Builder、Google Skills、Microsoft MVP、Salesforce Trailhead、Cisco Learning Network。ブラウザで開く必要がある(AgentCore Browser)。
- 取得を拒否される(403など): Snowflake、pmi.org、Microsoftの日本語ニュース、LinuCのキャンペーンページ、情報処理学会の一部。
- 専用ページが無い: AWSとGoogle Cloudの期間限定キャンペーン、AWSの試験終了の一覧、各社のAmbassadorやMVP。ブログの本文から拾う。
- 試験日が決まっていない(随時受験): Oracle、CNCF、HashiCorp、Databricksなど。版の切り替え、終了、キャンペーンだけを予定にする。

## 注意

- `others.md`のIPAの行は、春と秋の年2回という古い書き方になっている。IPAの日程は`national.md`(前期・後期のCBT)を正とする。
- Google系のサイトは、無いページでもHTTP 200を返す。リンク切れは、ページのタイトルや本文で判定する。
- 未確認の公式ページ: Microsoft Top Partner Engineer Award、Google Cloud Partner Top Engineerの本体サイト、Champion Innovators、Microsoftの日本のパートナー向けブログ(Azure Base)。
