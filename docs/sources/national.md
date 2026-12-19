# 国家試験・団体試験の情報源(調査日 2026-12-19)

確認方法: curlでHTTPステータスとRSSの中身(先頭)を確認。「確認済」=200で取得できた。「未確認」=開けない、または内容を読めていない。
CompTIAとPMIは取得を弾かれたため、ブラウザ相当の取得が要る。

## 1. 情報源一覧

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IPA 情報処理技術者試験 トップ | 国家試験 | https://www.ipa.go.jp/shiken/ | 新着一覧(日程、申込、バウチャー、合格発表)、各試験区分へのリンク | HTML | 毎日 | 通年 | 確認済。2026-12-17時点で新着に「令和8年度後期のバウチャー購入申込期間」「特別措置試験の申込期間」等 |
| IPA お知らせ(試験カテゴリ) | 国家試験 | https://www.ipa.go.jp/news/index.html?=exam | 試験関連のお知らせ一覧 | HTML(絞り込みはクエリ) | 毎日 | 通年 | トップのリンクから抽出。ページ自体は未取得(絞り込みの効きは未確認) |
| IPA お知らせ RSS | 国家試験 | https://www.ipa.go.jp/about/newsonly-rss.rdf | IPA全体のお知らせ(試験以外も混在) | RSS(RDF) | 毎日 | 通年 | 確認済(rdf+xml)。試験記事はタイトルで絞る必要あり。試験専用フィードは見つからず(推測: 無い) |
| IPA プレスRSS | 国家試験 | https://www.ipa.go.jp/about/press-rss.rdf | 報道発表(制度見直しなど大きい発表) | RSS(RDF) | 毎週 | 通年 | 確認済 |
| IPA 試験制度の見直し(2027年度新制度) | 国家試験 | https://www.ipa.go.jp/shiken/minaoshi/index.html | 2027年度からの新試験制度、新試験区分体系、サンプル問題(2026-06-22掲載、10-30更新)、シラバス(2026-06-30掲載、10-30更新) | HTML | 毎週 | 2027年度から移行(具体的な切替日は未確認) | 確認済。再編の一次情報 |
| IPA 令和8年度前期試験の日程・申込 | 国家試験 | https://www.ipa.go.jp/shiken/2026/r08zenki_schedule.html | AP・高度・SC前期試験(CBT)の日程、申込、合格発表日。公開2026-12-11、更新12-17 | HTML | 毎日 | 前期=春。申込は2027年1月9日、2月2日などの日付が記載 | 確認済。SC合格者の登録申請期限を2月15日から延長予定で、12月中に案内予定 |
| IPA 令和8年度後期バウチャー購入 | 国家試験 | https://www.ipa.go.jp/shiken/2026/r08kou_voucher.html | バウチャーチケット購入申込期間(2027-01-13 10時〜02-01 17時など) | HTML | 毎日 | 2027年1〜2月 | 確認済。ITパスポート・SG・FEのバウチャーは2027年1月中旬再開予定との記載 |
| IPA 試験区分の一覧 | 国家試験 | https://www.ipa.go.jp/shiken/kubun/list.html | 全区分(IP、SG、FE、AP、高度、SC)の概要 | HTML | 毎月 | 通年 | 確認済。区分別は /shiken/kubun/sc.html(情報処理安全確保支援士)等。ipa.go.jp/shiken/kubun/{ip,sg,fe,ap,sc,...}.html |
| IPA 合格発表 | 国家試験 | https://www.ipa.go.jp/shiken/goukaku/index.html | 合格発表 | HTML | 毎週 | 各試験の約1〜2か月後 | トップのリンクから抽出、ページは未取得 |
| IPA 情報処理安全確保支援士(登録) | 国家試験 | https://www.ipa.go.jp/jinzai/riss/index.html | 登録申請、登録日(次回2027-04-01)、講習 | HTML | 毎週 | 登録は年2回(4月・10月、前期合格者は4/1登録に向けて申請) | 確認済 |
| IPA メールニュース | 国家試験 | https://www.ipa.go.jp/mailnews.html | メール配信 | メール | - | - | リンクのみ確認。メール購読はAIが読めないので代替はRSS |
| JDLA お知らせ | 団体 | https://www.jdla.org/news/ | 協会全体のニュース(試験、キャンペーン含む) | HTML | 毎週 | 通年 | 確認済 |
| JDLA RSS | 団体 | https://www.jdla.org/feed/ | 協会全体のニュース。試験以外が大半(AI利用規程の公開、イベント) | RSS(WordPress) | 毎日 | 通年 | 確認済 |
| JDLA G検定 | 団体 | https://www.jdla.org/certificate/general/ | 年間日程(オンライン/会場)、申込期間、個人/団体別 | HTML(表) | 毎週 | 2027年は6回(G2027#1 2027-01-16、#2 03-05/06、#3 05-08、#4 07-02/03、#5 09-04、#6 11-05/06)。#1の個人申込は2026-11-13〜2027-01-08、団体は〜2026-12-25 | 確認済。日程は年初前後に発表。会場試験はGenerative AI Testと同じシステム |
| JDLA E資格 | 団体 | https://www.jdla.org/certificate/engineer/ | 日程、申込期間、シラバス版、認定プログラム | HTML | 毎週 | E2027#1 2027-02-19〜21(申込2026-12-01〜前日)、E2027#2 2027-08-27〜29(申込2027-06-01〜) | 確認済。シラバスはE2026#2から改訂版を適用 |
| JDLA Generative AI Test(生成AI試験) | 団体 | https://www.jdla.org/certificate/generativeai/ | 試験概要、問合せ先 | HTML | 毎週 | 未確認 | 確認済(200)。日程は未読。G検定ページに「会場試験はGenerative AI Testと同じシステム」とあり、関係を要確認 |
| LinuC お知らせ | 団体(LPI-Japan) | https://linuc.org/news/ | 試験日程、バージョン、キャンペーン等 | HTML | 毎週 | 通年 | 確認済(トップに2026-12-18、12-15の更新あり) |
| LinuC RSS | 団体(LPI-Japan) | https://linuc.org/feed/ | 同上 | RSS(WordPress) | 毎日 | 通年 | 確認済 |
| LinuC 試験概要 | 団体(LPI-Japan) | https://linuc.org/exam/ | 試験区分(レベル1〜3)、バージョン | HTML | 毎月 | 通年(CBT随時受験) | 確認済。/exam/schedule/ は404。キャンペーンは https://linuc.org/campaign/ が403(ブロック。未確認) |
| OSS-DB(トップ) | 団体(LPI-Japan) | https://oss-db.jp/ | お知らせ、試験概要、キャンペーン | HTML(Next.js) | 毎週 | 通年(随時受験) | 確認済。RSS無し(/feedは404)。お知らせは https://oss-db.jp/information (200、本文の取得にJS描画が要る可能性あり) |
| OSS-DB 認定者数上位企業ランキング | 団体(LPI-Japan) | https://oss-db.jp/award2026 | 企業向けランキング(2025-07-01〜2026-06-30集計) | HTML | 毎月 | 年1回(時期は未確認) | 確認済。受賞者発表に近い。個人の賞ではなく企業ランキング |
| HTML5プロフェッショナル認定試験 お知らせ | 団体(LPI-Japan) | https://html5exam.jp/news/ | お知らせ、試験情報 | HTML | 毎週 | 通年 | 確認済 |
| HTML5プロフェッショナル RSS | 団体(LPI-Japan) | https://html5exam.jp/news/feed/ | 同上 | RSS | 毎日 | 通年 | 確認済 |
| LPI(Linux Professional Institute) ブログ | 団体(海外) | https://www.lpi.org/blog/ | 試験の版の切替、新設、ベータ、キャンペーン | HTML | 毎週 | 通年 | 確認済 |
| LPI RSS | 団体(海外) | https://www.lpi.org/feed/ | 同上 | RSS(WordPress) | 毎日 | 通年 | 確認済。ブログ限定は https://www.lpi.org/feed?article_type=blog(未取得) |
| CompTIA ブログ(日本語) | 団体(海外) | https://www.comptia.org/ja-jp/blog/ | 試験の改訂、新設、日本向け情報 | HTML | 毎週 | 通年 | 確認済(200)。日本語は件数が少ない(推測) |
| CompTIA ブログ(英語) | 団体(海外) | https://www.comptia.org/en-us/blog/ | 試験改訂、リタイア、キャンペーン | HTML(Next.js) | 毎週 | 通年 | 確認済(200)。RSSは /blog/rss、/blog/feed ともに404でフィード無し |
| CompTIA 試験一覧 | 団体(海外) | https://www.comptia.org/en-us/certifications/ | 資格別ページ(例: https://www.comptia.org/en-us/certifications/a/ は200)。各ページに現行版、リタイア日、新版 | HTML(JS描画の可能性あり) | 毎月 | 通年。版は約3年周期(推測) | 確認済。リタイア予定は各資格ページにあることが多いが、全体表は未確認 |
| 統計検定 トップ | 団体(統計質保証推進協会) | https://www.toukei-kentei.jp/ | 試験案内、日程 | HTML | 毎月 | CBT随時と年2回の統一日(日程は要確認) | 確認済 |
| 統計検定 お知らせ | 団体 | https://www.toukei-kentei.jp/news | お知らせ(日程、申込、結果) | HTML | 毎週 | 通年 | 確認済 |
| 統計検定 RSS | 団体 | https://www.toukei-kentei.jp/news/rss.xml | 同上 | RSS | 毎日 | 通年 | 確認済 |
| 統計検定 級・日程 | 団体 | https://www.toukei-kentei.jp/grade | 級別情報、次回検定日 | HTML | 毎週 | ページに「次回検定 2027年11月7日(日)」とあるがどの級かは未確認 | 確認済。/exam/ は /grade にリダイレクト |
| データサイエンティスト検定 トップ | 団体(データサイエンティスト協会) | https://www.datascientist.or.jp/ | お知らせ(合否発表など) | HTML | 毎週 | 年2〜3回の実施(第13回=2026年6月。推測: 次回は秋〜冬) | 確認済 |
| データサイエンティスト検定 お知らせ | 団体 | https://www.datascientist.or.jp/news/ | お知らせ | HTML | 毎週 | 通年 | 確認済 |
| データサイエンティスト検定 RSS | 団体 | https://www.datascientist.or.jp/feed/ | 協会全体のお知らせ(試験以外も混在) | RSS(WordPress) | 毎日 | 通年 | 確認済 |
| データサイエンティスト検定 試験案内 | 団体 | https://www.datascientist.or.jp/dscertification/ | 検定概要、受験準備、結果 | HTML | 毎週 | 通年 | 確認済(トップのリンクから抽出。/dscertification/results/、/preparation/ もあり。直接のGETは未実施)。/dscertificate/ は404なので注意 |
| Pythonエンジニア認定試験(Pythonic Exam) | 団体(Pythonエンジニア育成推進協会) | https://pythonic-exam.com/ | 試験日程、お知らせ、受験者インタビュー | HTML(WordPress) | 毎週 | 通年(随時CBT。試験日程は推測) | 確認済。www付きはapexにリダイレクト。ブログ記事が毎日更新されるため、お知らせの抽出が要る。/news は404 |
| Pythonic Exam フィード | 団体 | https://pythonic-exam.com/feed | 全記事(お知らせ、インタビュー混在) | RSS(WordPress) | 毎日 | 通年 | 確認済(200)。試験以外のノイズが多い |
| Pythonic Exam 試験概要 | 団体 | https://pythonic-exam.com/exam | 試験種別、料金 | HTML | 毎月 | 通年 | 確認済 |
| 生成AIパスポート(GUGA) | 団体(一般社団法人生成AI活用普及協会) | https://guga.or.jp/generativeaiexam/ | 試験案内、日程、結果。ページに「2027年注目の変化 AIリテラシーは、AXリテラシーへ」とあり、2027年に名称・内容の変更の可能性。2026年は全5回 | HTML | 毎週 | 年5回程度(2026年実績。2027年は未確認) | 確認済 |
| GUGA お知らせ | 団体 | https://guga.or.jp/news/ | お知らせ | HTML | 毎週 | 通年 | 確認済 |
| GUGA RSS | 団体 | https://guga.or.jp/feed/ | 同上 | RSS(WordPress) | 毎日 | 通年 | 確認済 |
| ITIL(AXELOS) | 団体(海外) | https://www.axelos.com/certifications/itil-service-management | ITIL 4の資格構成、改訂 | HTML | 毎月 | 通年 | 確認済(200)。ITILの試験運営は現在PeopleCertに移管済(推測。要確認) |
| ITIL(PeopleCert 日本語) | 団体(海外) | https://www.peoplecert.org/jp/browse-certifications/it-governance-and-service-management/ITIL-1 | ITIL資格の概要 | HTML(JS描画の可能性) | 毎月 | 通年(随時受験) | 確認済(200)。ニュースページは /news、/jp/news とも404(not-found)。キャンペーンやバウチャーのページは未確認 |
| PMI日本支部 | 団体(PMI) | https://www.pmi-japan.org/ | お知らせ、PMP関連、イベント | HTML | 毎週 | 通年 | 確認済 |
| PMI日本支部 RSS | 団体(PMI) | https://www.pmi-japan.org/feed | 同上 | RSS(WordPress) | 毎日 | 通年 | 確認済。試験以外が多い(推測) |
| PMI本部 PMP | 団体(PMI) | https://www.pmi.org/certifications/project-management-pmp | 試験内容(ECO)改訂、料金、手続き | HTML | 毎月 | 通年(随時受験) | 未確認: curlに403。ブラウザ相当で取得が必要。RSSも403で確認不可 |

## 2. キャンペーン専用ページ(確認できたものと確認できなかったもの)

| 対象 | URL | 状態 |
| --- | --- | --- |
| IPA バウチャー | https://www.ipa.go.jp/shiken/2026/r08kou_voucher.html | 確認済。購入期間の案内。年度ごとにURLが変わる(2026/r08kou_...) |
| LinuC | https://linuc.org/campaign/ | 403(ブロック)。ブラウザ経由かお知らせ経由で拾う |
| OSS-DB | https://oss-db.jp/campaign | 404。キャンペーンはお知らせ(/information)に載る(推測) |
| JDLA/GUGA/統計検定/DS検定/Python | 専用ページは見つからず | お知らせRSSで検知する |
| CompTIA / PeopleCert / PMI | 専用ページ未確認 | CompTIAは英語ブログ、PeopleCertは試験ページ。PMIは403のため未確認 |

## 3. 備考

- RSSがある(AI不要で変更検知可): IPA(お知らせ、プレス)、JDLA、LinuC、HTML5、LPI、統計検定、DS検定、GUGA、PMI日本、Pythonic Exam。
- RSS無し: IPA試験専用、OSS-DB、CompTIA(英語・日本語)、PeopleCert、AXELOS、PMI本部。
- 日付の抽出が最も確実なのは、IPAの各年度ページ、JDLAのG検定・E資格ページ(表形式)。
- IPA 2027年度の新試験制度は、見直しページ(/shiken/minaoshi/)と、サンプル問題・シラバスの更新履歴で追える。移行の具体的な日付は今回読めていない。

## 4. 取り込みの難しい情報源

- PMI本部(pmi.org): curlで403。ブラウザ自動操作が要る。RSSも403。
- LinuCのキャンペーンページ: 403。
- CompTIA、PeopleCert: Next.jsなどのJS描画でフィードが無い。取得はブラウザ描画が要る可能性(本文の取得は未検証)。
- OSS-DB: Next.jsでRSS無し。お知らせの本文がJS描画の可能性。
- IPA: 試験専用のフィードが無く、お知らせRSSは全体混在。新着ページのHTML差分が確実。公開PDFの公募要項(日程の正式版)はPDFのみの場合がある(今回は未確認)。
- Pythonic Exam、IPA、統計検定、DS検定: 試験以外の記事が多く、RSSのノイズ除去が要る。
- 統計検定の日程表: 級ごとに年間日程が載る場所が分散(未確認)。
- 今回未確認: IPA 令和8年度後期の確定日程ページ、IPA 合格発表ページ、LPI-Japan各試験のキャンペーン詳細、JDLA Generative AI Testの日程。
