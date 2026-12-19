# AWS・Google Cloud・Microsoft以外のベンダー資格と賞の情報源(調査日 2026-12-19)

凡例: 「確認」はcurlでHTTP 200を確かめたもの。403/429/接続不可は「未確認(取得拒否)」と書く。RSSはHTTP 200を確かめたものだけ「RSSあり」と書く(中身の健全性までは未検証)。
1年の時期は多くが推測。推測は「(推測)」と明記した。

## 1. ベンダー資格

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| Oracle 認定資格(日本) | 資格 | https://www.oracle.com/jp/education/certification/ | 資格体系、試験の版、リタイア予定、キャンペーン告知 | HTML(JS一部の可能性) | 毎週 | 通年。試験は随時(Pearson VUE)、固定日なし | 確認(education.oracle.comは上記へ転送)。Oracle全体のRSS一覧 https://www.oracle.com/corporate/rss/ は確認。資格専用フィードは未確認。Java/OCI/Database系はSIerで受験者が多い |
| Oracle Japan ニュース | 資格・キャンペーン | https://www.oracle.com/jp/news/ | 日本向けリリース、割引・無料受験キャンペーン | HTML | 毎週 | 通年 | 確認。資格専用ではないので絞り込みが要る |
| Salesforce 認定資格(Trailhead) | 資格 | https://trailhead.salesforce.com/ja/credentials/platformadministrator | 資格ごとの概要、試験範囲、受験料。リリース(春夏冬)に伴う試験更新 | JS描画(Trailhead) | 毎月 | 年3回のリリース(Spring/Summer/Winter)に合わせ更新、維持管理のリリース更新も同周期(推測) | 確認(200)。静的取得で本文が取れるかは未確認。/ja/credentials/ 直下は404 |
| Salesforce 日本ブログ | 資格・キャンペーン | https://www.salesforce.com/jp/blog/feed/ | 日本向けの告知、Trailhead/Trailblazer関連 | ブログ/RSS | 毎週 | 通年 | RSSあり(確認)。資格情報は少なめ |
| Trailblazer Community | コミュニティ表彰 | https://trailhead.salesforce.com/trailblazercommunity | MVP、Ranger等の紹介、グループイベント | JS描画 | 毎月 | 不明 | 確認(200)。Salesforce MVPの選出時期は未確認 |
| Salesforce Admin ブログ | 資格 | https://admin.salesforce.com/blog | 認定試験の更新・リリース情報 | ブログ | 毎月 | リリース周期 | 未確認(403)。/feed も403 |
| CNCF 認定資格トップ(CKA/CKAD/CKS/KCNA/KCSA等) | 資格 | https://www.cncf.io/training/certification/ | 資格一覧、各資格ページ(例 /cka/ /kcna/ は確認) | HTML | 毎月 | 通年。Kubernetesのマイナー版(年3回、概ね4月・8月・12月(推測))に合わせて試験が更新される | 確認。試験の版更新は主にLinux Foundation側ページに出る |
| Linux Foundation Training 資格カタログ | 資格 | https://training.linuxfoundation.org/certification-catalog/ | 全認定の一覧、価格、試験の版、バンドル | HTML | 毎週 | 通年。Black Friday/Cyber Monday(11月下旬)、年末年始、KubeCon時期に大型割引(推測) | 確認。CKA個別: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/ 、KCNA: https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/ (確認)。training側ブログの/feed/は404 |
| CKA/CKAD/CKS 受験手順・カリキュラム変更 | 資格 | https://docs.linuxfoundation.org/tc-docs/certification/ | 試験範囲(curriculum)の版切り替え、受験ルール | HTML | 毎月 | Kubernetes版更新に連動(推測) | ディレクトリ直下は未確認。個別URL(important-instructions-...)は404なので、パスは再調査が要る |
| Kubestronaut | 称号 | https://www.cncf.io/training/kubestronaut/ | 称号の条件(CKA/CKAD/CKS/KCNA/KCSAの5つ全部合格)、特典 | HTML | 毎月 | 通年(随時付与) | 確認。条件変更や特典(割引等)を拾う。Golden Kubestronautの案内も同系統(未確認) |
| CNCF ブログ | 資格・賞 | https://www.cncf.io/blog/feed/ | 認定プログラム発表、Kubestronaut、Ambassador告知 | ブログ/RSS | 毎週 | 通年 | RSSあり(確認)。https://www.cncf.io/announcements/feed/ も確認。/blog/category/certification/ は404 |
| Linux Foundation(日本語) | 資格 | https://www.linuxfoundation.org/ja-jp/ | 日本語の告知、LF Japan | HTML | 毎月 | 通年 | 確認(旧 linuxfoundation.jp から転送) |
| HashiCorp 認定資格 | 資格 | https://developer.hashicorp.com/certifications | Terraform/Vault/Consul認定、試験の版、リタイア | HTML | 毎月 | 通年。試験版は不定期 | 確認。ブログ https://www.hashicorp.com/blog/feed.xml はRSSあり(確認)。他のhashicorp.com直下URLは429で未確認(アクセス制限) |
| Databricks 認定資格 | 資格 | https://www.databricks.com/jp/learn/training/certification | 資格一覧、試験の版切り替え、バウチャー | HTML(JS一部) | 毎月 | Data + AI Summit(例年6月、サンフランシスコ(推測))前後にキャンペーン | 確認(日本語版200)。英語版 https://www.databricks.com/learn/training/certification (確認)。RSS https://www.databricks.com/feed (確認、ブログ全体)。/blog/rss.xml は404 |
| Databricks イベント | キャンペーン | https://www.databricks.com/dataaisummit | Summitの日程、特典 | HTML | 毎月 | 6月頃(推測) | 確認 |
| Snowflake 認定資格 | 資格 | https://learn.snowflake.com/en/certifications/ | SnowPro各資格、試験の版 | HTML | 毎月 | 通年。Snowflake Summit(例年6月(推測))前後に更新 | 確認(200)。snowflake.com本体(ブログ、日本語ページ、/feed/)は全て403で取得拒否、未確認 |
| Cisco 認定資格(CCNA/CCNP等) | 資格 | https://learningnetwork.cisco.com/s/ | 資格体系、試験の版切り替え、リタイア告知 | JS描画(Salesforce系Community) | 毎月 | 試験の版切り替えは不定期 | learningnetwork は200だが静的取得で本文が取れるかは未確認。日本語公式 https://www.cisco.com/site/jp/ja/learn/training-certifications/certifications/index.html は403で未確認 |
| Red Hat 認定資格(RHCSA/RHCE等) | 資格 | https://www.redhat.com/ja/services/training-and-certification | 資格一覧、試験の版(RHEL10等)、割引 | HTML | 毎月 | RHELメジャー版リリース(例年5月頃(推測))後に試験が更新 | 確認(日本語)。ブログRSS https://www.redhat.com/ja/rss/blog と https://www.redhat.com/en/rss/blog は確認。旧URL /ja/services/certification は404 |
| LPI(Linux Professional Institute) | 資格 | https://www.lpi.org/ja/ | LPIC試験の版、新設 | HTML | 毎月 | 通年 | 確認。ブログRSS https://www.lpi.org/blog/feed/ 確認。日本のLPI-Japan https://lpi.or.jp/ は200だが /news は403。日本のSIerではLPICの受験者が多い |
| Datadog 認定資格 | 資格 | https://www.datadoghq.com/ja/certification/overview/ | 資格一覧、試験の追加 | HTML | 毎月 | 通年。DASH(例年6月頃(推測)) | 確認(日本語)。ブログRSS https://www.datadoghq.com/ja/blog/index.xml と https://www.datadoghq.com/blog/index.xml は確認 |
| Okta 認定資格 | 資格 | https://www.okta.com/ja-jp/services/certification/ | 資格一覧、試験案内 | HTML | 毎月 | 通年 | 確認。learn.okta.com は接続不可(未確認)。Oktaブログの /blog/feed/ は404 |
| さくらインターネット | 資格・キャンペーン | https://www.sakura.ad.jp/corporate/information/ | お知らせ(認定制度があれば掲載) | HTML | 毎月 | 不明 | 確認(/information/ から転送)。RSSは見つからず(/feed/ と /news/ は404)。専用の認定資格の公式ページは確認できず。さくらのクラウド https://cloud.sakura.ad.jp/ は確認。「さくらのクラウド認定」等の有無は未確認、要追加調査 |
| SORACOM 認定(SORACOM認定プログラム) | 資格 | https://soracom.jp/ | 認定プログラム、キャンペーン | HTML | 毎月 | 不明 | 確認(トップのみ)。/certification/ は404、/blog/ も404。ブログ https://blog.soracom.com/ja-jp/ とRSS https://blog.soracom.com/ja-jp/feed/ は確認。ドキュメント https://users.soracom.io/ja-jp/ は確認。認定の公式URLは未確認 |
| 情報処理技術者試験(IPA) | 資格(日本国家試験) | https://www.ipa.go.jp/shiken/ | 試験日程、申込期間、合格発表、制度変更、CBT化 | HTML | 毎週 | 春期(4月)・秋期(10月)の年2回、申込は約2か月前、合格発表は約2か月後(推測)。情報処理安全確保支援士は4月・10月、IT系区分の一部はCBTで通年 | 確認。他ベンダーでないが日本のSIerで最多受験のため掲載。区分別 https://www.ipa.go.jp/shiken/kubun/ は確認。RSS: https://www.ipa.go.jp/about/newsonly-rss.rdf と https://www.ipa.go.jp/about/press-rss.rdf はIPAトップのlinkタグで確認、アクセス自体は未実施。/shiken/schedule/ は404 |
| PMI日本支部 / PMP | 資格 | https://www.pmi-japan.org/ | PMP、試験の版 | HTML | 毎月 | 通年 | 確認。pmi.org は403で未確認 |
| (ISC)2 | 資格 | https://www.isc2.org/ | CISSP等の試験更新 | HTML | 毎月 | 通年(CISSPは3年ごとにアウトライン改訂(推測)) | 確認(トップのみ) |
| CompTIA(日本語) | 資格 | https://www.comptia.org/ja-jp/ | Security+等の試験版、バウチャー | HTML | 毎月 | 通年 | 確認(旧 comptia.jp から転送) |

## 2. ベンダー・コミュニティ表彰

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| CNCF Ambassador | コミュニティ表彰 | https://www.cncf.io/people/ambassadors/ | 現Ambassador、応募方法 | HTML | 毎月 | 応募は年に1〜2回(推測) | 確認。選出告知はCNCFブログ(RSS)に出る見込み |
| CNCF Awards(Community Awards等) | 表彰 | https://www.cncf.io/blog/feed/ | KubeCon時の表彰発表 | RSS | 毎週 | KubeCon各回(春欧州、夏中国・日本、秋北米(推測)) | /awards/ は404。公式ページは未確認、RSSから拾う |
| Snowflake Data Superhero | コミュニティ表彰 | https://www.snowflake.com/en/behind-the-cloud/data-superheroes/ | 現Data Superhero、応募 | HTML | 毎月 | 年1回の選出(推測) | 未確認(403)。サイト全体が取得拒否。ブラウザ描画が要る可能性 |
| Databricks MVP | コミュニティ表彰 | https://community.databricks.com/ | MVPプログラム案内 | HTML(コミュニティ) | 毎月 | 不明 | 未確認(403)。プログラムの公式ページURLは未確認 |
| Salesforce MVP / Trailblazer | コミュニティ表彰 | https://trailhead.salesforce.com/trailblazercommunity | MVP選出、Ranger到達条件 | JS描画 | 毎月 | MVPは年1回選出(推測) | 確認(トップのみ) |
| HashiCorp Ambassador | コミュニティ表彰 | https://www.hashicorp.com/blog/feed.xml | Ambassador選出告知 | RSS | 毎月 | 不明 | 専用ページは未確認。RSS上の言及で拾う(推測) |
| Datadog Ambassador / Okta / Red Hat Champion / Cisco Champion | コミュニティ表彰 | (各社ブログのRSS) | 各社の表彰 | - | 毎月 | 不明 | 専用ページ未確認。Red Hat https://www.redhat.com/ja/rss/blog 、Datadog https://www.datadoghq.com/ja/blog/index.xml のRSSで言及を拾う |
| SORACOM UG / SORACOM Ambassador | コミュニティ表彰 | https://blog.soracom.com/ja-jp/feed/ | コミュニティ活動、表彰告知 | RSS | 毎月 | 不明 | 専用ページは未確認 |

## 3. 日本の学生・若手向けの賞とコンテスト

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| 未踏事業(IPA)全体 | 支援・表彰 | https://www.ipa.go.jp/jinzai/mitou/ | 公募、採択、成果報告会、スーパークリエータ認定 | HTML | 毎週 | 未踏IT人材発掘・育成事業は例年、公募が春〜初夏、採択後に年度で活動、成果報告会は年度末(推測)。ページ内に年度別リンクあり | 確認。年度別ページは「/jinzai/mitou/advanced/2026second/」のような形式でトップに列挙(2026first/2026second/2027first等を確認) |
| 未踏アドバンスト事業 | 支援 | https://www.ipa.go.jp/jinzai/mitou/advanced/index.html | 公募要項、スケジュール | HTML | 毎週 | 年度ごとに first/second の期あり。2027first のページがトップにリンクされている | トップのリンクから確認。advanced/index.html 自体のアクセスは未実施 |
| IPA 新着情報RSS | 変更検知 | https://www.ipa.go.jp/about/newsonly-rss.rdf | IPA全体の新着(未踏・試験・キャンプ含む) | RSS(RDF) | 毎日 | 通年 | linkタグで確認。取得は未実施。AIを動かさず検知する第一候補。https://www.ipa.go.jp/about/press-rss.rdf(プレス) と https://www.ipa.go.jp/security/alert-rss.rdf(注意喚起)もトップで確認 |
| セキュリティ・キャンプ(IPA) | 学生向けプログラム | https://www.ipa.go.jp/jinzai/security-camp/ | 全国大会・地方大会の募集、日程 | HTML | 毎週 | 全国大会は例年8月、募集は春〜初夏(推測) | 確認 |
| SECCON | CTF | https://www.seccon.jp/15/ | CTF予選・決勝の日程、参加登録、結果 | HTML | 毎月 | 予選は例年秋(10〜12月)、決勝は年明け〜春(推測) | 確認(www.seccon.jp は /15/ へ転送、第15回)。更新はX https://x.com/seccon でも流れるが、取得可否は未確認。score.seccon.jp は接続不可 |
| 情報処理学会 山下記念研究賞 | 表彰 | https://www.ipsj.or.jp/award/yamashita.html | 受賞者、対象研究会 | HTML | 毎月 | 研究会ごとに年1回(推測)、全国大会(例年3月)で表彰(推測) | 確認(200)。他の情報処理学会表彰ページ /award/ は403、/award/youngaward.html 等は404でURL要再調査 |
| 情報処理学会 トップ | 表彰・イベント | https://www.ipsj.or.jp/ | 全国大会、論文賞、学生奨励賞等の告知 | HTML | 毎月 | 全国大会は3月頃(推測) | 確認。/topics/ /rss/ /kenkyukai/event/ は403で未確認(取得拒否)。RSSがあるかは不明 |
| 情報セキュリティ関連(JNSA等) | 賞 | https://www.jssec.org/ | 日本セキュリティ・マネジメント学会 | HTML | 毎月 | 不明 | 確認(トップのみ)。表彰の有無は未確認、優先度低 |

## 4. 取り込みの難しい情報源

- 403/429で静的取得できない: snowflake.com全般、community.databricks.com、cisco.com日本語ページ、pmi.org、admin.salesforce.com、lpi.or.jpの一部、ipsj.or.jpの一部(/award/ /topics/ /rss/)、hashicorp.com直下(429は一時的な可能性)。ブラウザツール(AgentCoreのBrowser)が要る、またはUser-Agent次第の可能性(推測)。
- JS描画: Trailhead(Salesforce資格、Trailblazer Community)、Cisco Learning Network。
- 接続不可: learn.okta.com、score.seccon.jp、jitec.ipa.go.jp、mitou.ipa.go.jp(いずれも調査時点)。
- 専用の公式ページが見つからない: さくらインターネット・SORACOMの資格、各社のAmbassador/MVP類、CNCF Awards。ブログのRSSで言及を拾う方式になる。
- 試験日が固定でなく随時(Pearson VUE等の予約制): Oracle、CNCF/LF、HashiCorp、Databricks、Snowflake、Cisco。カレンダー上は「通年随時」と、版切り替え・キャンペーン・リタイアのイベントが中心になる。
- 定期的な試験日があるのはIPA(春秋)と、CBT以外の一部のみ。IPA、SECCON、未踏、セキュリティ・キャンプが日付ベースの予定を多く含む。
- RSSで変更検知できる主なもの: CNCF(blog/announcements)、HashiCorp、Red Hat、Datadog、LPI、Databricks(/feed)、Salesforce JP、SORACOM blog、Oracle(corporate/rss)、IPA(rdf)。
