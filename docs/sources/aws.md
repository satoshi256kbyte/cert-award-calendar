# AWS 情報源(認定・キャンペーン・日本の表彰・APNブログ)
調査日: 2026-12-19 / 担当: AWS。URLは2026-12-19にcurlで開いて確認済み(HTTP 200)。確認できないものは「未確認」と明記。

## 1. AWS認定(試験・ベータ・終了・新設・Microcredentials・更新)
| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| AWS認定 トップ(日本語) | 認定 | https://aws.amazon.com/jp/certification/ | 全認定の一覧、最新情報バナー(ベータ登録開始、試験更新、維持の新方式)、Microcredentialsの紹介、50%割引バウチャー特典、試験バウチャー購入への導線 | HTML(静的に近い。巨大で約500KB) | 毎週 | 通年 | 「最新情報」欄に日付なしの告知が並ぶ。日付は個別ブログで確認する必要あり |
| 近日公開のAWS認定(Coming soon)日本語 | 認定 | https://aws.amazon.com/jp/certification/coming-soon/ (英語: https://aws.amazon.com/certification/coming-soon/ 、`/jp/certification/beta-exam/` は同ページへ転送) | 試験更新・ベータ・新設の「主要な日程」(登録開始日、旧版の最終受験日、新版の受験開始日)、料金、言語 | HTML | 毎週 | 通年(新版切替は秋〜年明けに集中。推測) | 取得時点の内容はCloudOps(SOA-C03)の2025年分が残っており、更新が遅れる。ブログ側の方が新しい。必ずブログとの突き合わせが必要 |
| AWS Training and Certification Blog(英語) | ブログ/RSS | https://aws.amazon.com/blogs/training-and-certification/ ・RSS: https://aws.amazon.com/blogs/training-and-certification/feed/ | 試験更新の日程(登録開始/最終受験日/GA)、新設、ベータ、Microcredentials新規、月次の「Certification updates」 | ブログ+**RSS(RSS 2.0、最新は2026-10-27付)** | 毎日(RSSで差分検知) | 通年。月初に「Certification updates from AWS Training and Certification: <月> 2026」が出る | **最重要の変更検知源**。`/jp/blogs/training-and-certification/` とそのfeedは存在するが中身は英語で同一(サイズも同じ。日本語訳ではない) |
| 月次まとめ記事(例: 2026年9月) | ブログ | https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/ | MLA-C02ベータ(2026-09-01登録、09-29開始、MLA-C01英語最終 09-28、GA 2027-01-14)、SAP-C03(登録2026-10-27、GA 11-17、SAP-C02最終 11-16)、DVA-C03(DVA-C02最終 11-30)の日程 | ブログ | 毎月 | 月初 | 日程の一次情報。AIが日付を抽出する対象として最適 |
| 更新試験の登録開始記事 | ブログ | https://aws.amazon.com/blogs/training-and-certification/register-now-updated-developer-associate-and-solutions-architect-professional-exams/ | DVA-C03/SAP-C03の登録開始、旧版の最終受験日 | ブログ | 単発 | 2026-10-27 | 上記RSSに出る |
| AWS Certified AI Business Strategist 紹介 | ブログ/新設 | https://aws.amazon.com/blogs/training-and-certification/introducing-aws-certified-ai-business-strategist-built-for-the-people-who-scale-ai/ ・認定ページ https://aws.amazon.com/certification/certified-ai-business-strategist/ | 新設認定。ベータ登録 2026-09-01、受験開始 2026-09-29、英語・日本語。2027-02-15までの取得で early adopter バッジ | ブログ/HTML | 単発 | 2026-09 | GA(本試験)は2027-01-14開始(日本の表彰ブログの注記より) |
| Microcredentials 新規告知(例) | ブログ | https://aws.amazon.com/blogs/training-and-certification/prove-your-agentic-ai-skills-two-new-microcredentials-now-available/ (2026-09-29)、https://aws.amazon.com/blogs/training-and-certification/prove-your-data-analytics-skills-three-new-microcredentials-now-available/ (2026-07-30) | 新しいMicrocredentialsの追加 | ブログ(上記RSSに出る) | 毎週 | 通年(随時追加) | 日本語の紹介: https://aws.amazon.com/jp/blogs/news/microcredentials/ (2026-02-24) |
| Microcredentials カタログ(Skill Builder) | 認定 | https://skillbuilder.aws/category/type/microcredentials | 提供中のMicrocredentials一覧 | **JS描画**(取得HTMLは約8KBの殻のみ) | 毎月 | 通年 | ログイン不要で見えるかは未確認。クローラでは中身を取れない。代替として認定トップの記述とブログを使う |
| AWS再認定(日本語) | 認定/更新 | https://aws.amazon.com/jp/certification/recertification/ (英語: https://aws.amazon.com/certification/recertification/) | 「更新」(有効期限をさらに3年延長。試験ごとの方法を表で提示)と「維持」(Skill Builderでさらに1年維持)の新方式、試験別の再認定オプション | HTML | 毎月 | 通年 | トップページの「AWSスキルビルダーでAWS認定資格を維持する新しい方法」からの導線。維持の具体条件・提供開始日は本調査では未確認(Skill Builder側に詳細。ログイン要の可能性) |
| 試験前ポリシー(再受験等) | ポリシー | https://aws.amazon.com/jp/certification/policies/before-testing/ | 再受験の待機期間、受験ルール | HTML | 毎月 | 通年 | 再受験無料キャンペーンの有無はここでは確認できず。`/certification/policies/before-testing/exam-retake/` は404 |
| 試験準備(日本語) | 認定 | https://aws.amazon.com/jp/certification/certification-prep/ | 試験ガイド、準備コースへの導線 | HTML | 毎月 | 通年 | 日程情報は少ない |
| AWS What's New(全体RSS) | RSS | https://aws.amazon.com/about-aws/whats-new/recent/feed/ | AWS全般の新着。認定の告知は少なく、ノイズが多い | RSS | 毎日 | 通年 | 認定の補助情報にとどめる。主はT&C Blog RSS |
| AWS 日本語ブログ(認定タグ) | ブログ/RSS | https://aws.amazon.com/jp/blogs/news/tag/aws-certification/ ・RSS: https://aws.amazon.com/jp/blogs/news/tag/aws-certification/feed/ | 日本語の認定記事(例: 2026-12-09「ノンパートナーのエンジニアも Japan All AWS Credentials Engineers を目指そう！」https://aws.amazon.com/jp/blogs/news/2027-japan-all-aws-credentials-engineers/ ) | ブログ+**RSS** | 毎週 | 通年 | 件数は少ない(最新は2026-12-09、次が2026-03-18)。個人向け(パートナー外)の表彰案内はここに出る |

### 終了(リタイア)・版切替の確定済み日程(根拠付き)
- AWS Certified Advanced Networking – Specialty: **2026-12-31に終了**(根拠: https://aws.amazon.com/jp/blogs/psa/2027-japan-all-aws-credentials-engineers-criteria/ の注記)。専用の終了一覧ページは見つからず(`/certification/retiring-exams/` は404)。終了の公式一覧ページは未確認。
- SAP-C02 最終受験 2026-11-16 → SAP-C03 GA 2026-11-17。DVA-C02 最終受験 2026-11-30。MLA-C01 は英語 2026-09-28、全言語 2027-01-14で終了(根拠: 上記9月記事と登録開始記事)。
- CloudOps Engineer – Associate(SOA-C03): 2025-09-30開始、SOA-C02は2025-09-29最終(根拠: coming-soonページ)。
- 試験の版切替は「秋〜年明け」に集中している(2025-09、2026-09〜2027-01の事例からの推測)。

## 2. キャンペーン(割引・バウチャー)
| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| AWS認定者特典 | 恒常特典 | https://aws.amazon.com/certification/benefits/ | 認定取得者向けの50%割引バウチャー(再認定や他試験に使用)、イベント特典 | HTML | 毎月 | 通年 | 期間限定ではない常設の特典。日付は出ない |
| 試験バウチャー(法人一括)日本語 | 購入導線 | https://aws.amazon.com/jp/certification/bulk-voucher/ | 標準バウチャーの一括購入案内 | HTML | 毎月 | 通年 | キャンペーンではなく販売ページ |
| 期間限定の割引・再受験無料・ベータ割引 | キャンペーン | (専用の一覧ページは確認できず) | ベータ試験は$75(MLA-C02ベータの記事より)。割引・再受験無料は月次記事・T&C Blog・認定トップのバナー・re:Inventや Summit 時期の告知に出る | ブログ/HTML | 毎週 | re:Invent(12月)・Summit期・年末年始に出やすい(推測) | 専用ページが無いので、T&C Blog RSSの新着をAIに判定させる運用が現実的。個別のキャンペーン告知URLは本調査では未確認 |

## 3. 日本の表彰(AWS JAPAN APNブログ中心)
APNブログ(日本語)の正式名は「AWS JAPAN APN ブログ」。ここが日本の表彰の**一次情報**。
| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
|---|---|---|---|---|---|---|---|
| AWS JAPAN APN ブログ(全体) | ブログ/RSS | https://aws.amazon.com/jp/blogs/psa/ ・RSS: https://aws.amazon.com/jp/blogs/psa/feed/ | パートナー向けの全記事。表彰のクライテリア、申込方法、結果発表 | ブログ+**RSS(最新ビルド 2026-12-11、約48件)** | 毎日〜毎週 | 通年 | 表彰記事は全体の一部なので下のカテゴリRSSで絞る |
| カテゴリ APN_Japan_TIPS | ブログ/RSS | https://aws.amazon.com/jp/blogs/psa/category/apn_japan_tips/ ・RSS: https://aws.amazon.com/jp/blogs/psa/category/apn_japan_tips/feed/ | Top Engineers / All AWS Credentials Engineers / Jr. Champions / Ambassadors のクライテリア・申込方法・発表 | ブログ+**RSS(確認済み)** | 毎週 | 下記の年間サイクル | **日本の個人表彰の変更検知はこのRSSが最適** |
| カテゴリ Award | ブログ/RSS | https://aws.amazon.com/jp/blogs/psa/category/aws-partner-network/award/ ・RSS: https://aws.amazon.com/jp/blogs/psa/category/aws-partner-network/award/feed/ | AWS Japan Certification Award(企業表彰)、Authorized Instructor Award、Country AWS Partners of the Year | ブログ+**RSS(確認済み)** | 毎週 | 下記 | 企業向けの表彰 |
| タグ AWS Certification | ブログ/RSS | https://aws.amazon.com/jp/blogs/psa/tag/aws-certification/ ・RSS: https://aws.amazon.com/jp/blogs/psa/tag/aws-certification/feed/ | パートナー向けの認定関連(2件のみ。ほぼ更新なし) | ブログ+RSS | 毎月 | - | 優先度低。タグ名は他に「APN ALL AWS Certifications Engineers」「AWS ALL Certifications Engineers」「AWS Ambassador」「AWS Ambassadors」「AWS Certification Award」「Award」をRSSの<category>で確認 |
| Japan AWS Top Engineers | 個人表彰 | クライテリア https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-top-engineers-criteria/ (2025-12-19)、申込 https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-top-engineers-apply/ (2026-02-27)、発表 https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-top-engineers/ (2026-06-25) | 条件(活動対象期間 2025-04-01〜2026-03-31、認定は2026-04-30まで有効)、カテゴリー(Services/Software/Networking・Security・AI/ML Data Engineer)、申込期限 2026-03-31 23:59、結果は AWS Summit Japan 期間中にブログで発表 | ブログ(上記APN_Japan_TIPS RSSに出る) | 毎週 | **12月: クライテリア → 2月: 申込開始 → 3月末: 締切 → 6月(Summit Japan): 発表**(2025年度の実績) | 専用の公式トップページ(`/jp/partners/...`系)は見つからず404。ブログが唯一の一次情報。応募はBuilder IDでログインするフォーム(ログイン要・取り込み対象外) |
| Japan All AWS Credentials Engineers(旧 All AWS Certifications Engineers) | 個人表彰 | クライテリア https://aws.amazon.com/jp/blogs/psa/2027-japan-all-aws-credentials-engineers-criteria/ (2026-11-27)、前年申込 https://aws.amazon.com/jp/blogs/psa/2026-japan-all-aws-certifications-engineers-application/ (2026-02-27)、前年発表 https://aws.amazon.com/jp/blogs/psa/2026-japan-all-aws-certifications-engineers/ (2026-06-25)、非パートナー向け https://aws.amazon.com/jp/blogs/news/2027-japan-all-aws-credentials-engineers/ (2026-12-09) | **2027年度から名称変更し、Microcredentialsが対象に追加**。全認定+10のMicrocredentialsを保持。審査期間終了の2027-05-31まで有効が必要。予定: **2027年2月頃 申込案内・開始、2027年4月末 締切、2027年6月頃 発表**(変更の可能性あり) | ブログ | 毎週 | 11月: クライテリア → 2月: 申込 → 4月末: 締切 → 6月: 発表 | 現時点(2026-12-19)で最も直近の未来イベント。対象にAI Business Strategist(ベータ→2027-01-14本試験)を含む。Advanced Networking Specialtyは対象外 |
| Japan AWS Jr. Champions | 個人表彰 | クライテリア https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-jr-champions-criteria/ (2025-12-23)、申込 https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-jr-champions-apply/ (2026-01-30)、発表 https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-jr-champions/ (2026-06-25) | 社会人1〜3年目の若手。申込期間 2026-02-09〜2026-03-31 | ブログ | 毎週 | 12月下旬: クライテリア → 2月〜3月末: 申込 → 6月: 発表 | 2027年度のクライテリアは2026-12-19時点で未公開(例年12月に出るため近日公開の見込み。推測) |
| Japan AWS Ambassadors | 個人表彰 | 発表 https://aws.amazon.com/jp/blogs/psa/2026-japan-aws-ambassadors/ (2026-06-25)、紹介 https://aws.amazon.com/jp/blogs/psa/aws-ambassadors-2026/ (2026-09-30) | 受賞者発表と紹介。クライテリア記事は今回のRSSには見当たらず(未確認) | ブログ | 毎月 | 6月発表(他と同時) | 推薦制の可能性あり(推測)。グローバルのAmbassador公式ページは `/jp/ambassadors/` ・`/partners/aws-ambassador/` が404で見つからず |
| AWS Japan Certification Award(企業表彰) | 企業表彰 | 要項 https://aws.amazon.com/jp/blogs/psa/aws-japan-certification-award-2025-announcement/ (2025-11-25)、結果 https://aws.amazon.com/jp/blogs/psa/aws-japan-certification-award-2025/ (2026-06-18)、コメント集 https://aws.amazon.com/jp/blogs/psa/aws-japan-certification-award-2025-comment/ (2026-10-09) | 対象期間 2025-04-01〜2026-03-31の認定取得数。All Certifications Champion、Professional of the Year、AI Practitioner of the Year 等10部門 | ブログ(Award RSSに出る) | 毎週 | 11月: 要項 → 5〜6月: 結果 → 9〜10月: コメント集 | **2026年度(2026 Award)の要項は2026-12-19時点でRSSに未掲載**。例年11月だが2026年は遅れている(2024: 11-01、2025: 11-25)。近日公開されるか要監視 |
| Country AWS Partners of the Year(日本) | 企業表彰 | https://aws.amazon.com/jp/blogs/psa/country-aws-partner-of-the-year-2024/ (2025-05-08) | 国別Partner of the Year | ブログ | 毎月 | 春(2025年は5月) | 2025年度分の日本語記事はRSSで未確認 |
| Geo and Global AWS Partners of the Year(グローバル) | 企業表彰 | https://aws.amazon.com/jp/blogs/apn/ ・RSS: https://aws.amazon.com/jp/blogs/apn/feed/ | 例: 「Announcing the 2026 Geo and Global AWS Partners of the Year」。re:Invent期の発表 | ブログ+RSS | 毎週 | 11〜12月(re:Invent期) | **`/jp/blogs/apn/` は日本語ではなく英語のAPN Blog**。ブログ名「AWS JAPAN APN ブログ」と取り違えないこと。日本語版は `/jp/blogs/psa/` |
| AWS Community Builders | コミュニティ | https://builder.aws.com/community/community-builders (旧 `aws.amazon.com/developer/community/community-builders/` から転送) | プログラム概要、募集の案内 | HTML(JSを含む可能性大。本文取得は未確認) | 毎月 | 年1回程度の募集(推測) | 日本語版の専用ページは確認できず。申込期間の日付は未確認 |
| AWS Heroes | コミュニティ | https://builder.aws.com/community/heroes (旧 `/developer/community/heroes/` から転送) | Heroes紹介、新規Hero発表 | HTML(JS含む可能性大) | 毎月 | 随時(推測) | 推薦制。新規Heroの発表時期は不定。日本語専用ページは未確認 |
| AWS Partner関連の表彰(APN Blog) | 企業表彰 | https://aws.amazon.com/jp/blogs/apn/feed/ | Partner of the Year、Competency追加、re:Inventでのパートナー発表 | RSS(英語) | 毎週 | 11〜12月 | Partner Awards専用ページ(`/partners/awards/`, `/jp/partners/awards/`)は404。日本のパートナー向けは上のAward RSSで足りる |

## 4. 取り込み方の推奨(AIを動かさず変更検知できるもの)
1. https://aws.amazon.com/jp/blogs/psa/category/apn_japan_tips/feed/ (個人表彰: Top Engineers, Credentials Engineers, Jr. Champions, Ambassadors)
2. https://aws.amazon.com/jp/blogs/psa/category/aws-partner-network/award/feed/ (企業表彰)
3. https://aws.amazon.com/blogs/training-and-certification/feed/ (試験の更新・新設・ベータ・Microcredentials)
4. https://aws.amazon.com/jp/blogs/news/tag/aws-certification/feed/ (日本語の認定記事)
5. https://aws.amazon.com/jp/blogs/psa/feed/ (全体。上の1と2の取りこぼし確認用)
6. https://aws.amazon.com/jp/blogs/apn/feed/ (英語のPartner of the Year等)
RSSは全てcurlで取得でき、`lastBuildDate`と`<item>`の`pubDate`・`<link>`が入っている。いずれもUser-Agentを付けて取得した(UA無しの挙動は未確認)。

## 5. 年間カレンダーの骨格(日本の表彰。2025〜2026年の実績から)
- 11月: Certification Award 要項(2026年度分は未公開)、All Credentials Engineers クライテリア(2026-11-27公開済み)
- 12月: Top Engineers / Jr. Champions のクライテリア(例年12月中旬〜下旬。2027年度分は未公開)
- 1〜2月: 申込案内(Jr. Champions 1月末、Top Engineers・Credentials Engineers 2月末)
- 3月末〜4月末: 申込締切
- 6月: 受賞者発表(AWS Summit Japan期間。2026は6-25に4プログラム同時、Certification Awardは6-18)
- 9〜10月: Ambassadors紹介記事、Certification Award コメント集

## 6. 取り込みの難しい情報源
- Skill Builder(https://skillbuilder.aws/ ...): JS描画の殻のみ。Microcredentialsの詳細、認定維持の新方式の条件はここにあり、サインインが要る可能性が高い。ブログと認定トップで代替する。
- 表彰の応募フォーム(Builder IDでログイン): 取り込み不可。ブログに書かれた日付だけを使う。
- AWS認定アカウント(試験予約、バウチャー、特典の実際の適用): ログイン必須。公開されるのは特典の説明のみ。
- AWS Certification の `/coming-soon/` ページ: 取得可能だが古い告知が残り日付が更新遅れ。ブログとの突き合わせが必要。
- Community Builders / Heroes(builder.aws.com): ページは200だが本文がJS描画かは未確認。募集期間の日付は未確認。
- 試験の終了(リタイア)の一覧: 公式の専用ページは見つからず。個別ブログや表彰ブログの注記から拾うしかない。
- 期間限定の割引・再受験無料: 専用ページがなく、告知がブログやバナーに散らばる。
- 旧URLの変更が多い(`/jp/partners/...`系はすべて404、Community系は builder.aws.com へ転送)。リダイレクトを追従する設定が必要。
