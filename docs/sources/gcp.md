# Google Cloud 系の情報源(調査日 2026-12-19)

確認方法: curlでUser-Agentを付けて取得し、HTTPステータスとtitleを見た。Google系サイトは存在しないURLでもHTTP 200で「404」本文を返す(ソフト404)ため、titleと本文で判定した。サイズ約51KBでtitleが空のものはソフト404。

## 1. 認定(Google Cloud Certification)

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 認定資格 一覧(ja) | 認定一覧 | https://cloud.google.com/learn/certification?hl=ja | 全認定の一覧(Foundational/Associate/Professional)。2026-12-19時点のロール: Agentic Architect, Cloud Architect, Cloud Database Engineer, Cloud Developer, Data Engineer, Cloud DevOps Engineer, Cloud Security Engineer, Cloud Network Engineer, Machine Learning Engineer, Security Operations Engineer, Cloud Engineer, Google Workspace Administrator, Data Practitioner, Cloud Digital Leader, Generative AI Leader | HTML(約560KB、静的に取得可) | 毎週 | 通年。新設は不定期 | 一覧の差分で新設・終了を検知できる。ページの `?hl=ja` は取得できたが、本文が日本語かは未確認。 |
| 個別試験ページ | 認定詳細 | https://cloud.google.com/learn/certification/cloud-digital-leader 、https://cloud.google.com/learn/certification/generative-ai-leader 、https://cloud.google.com/learn/certification/agentic-architect/ 、https://cloud.google.com/learn/certification/data-practitioner 、https://cloud.google.com/learn/certification/security-operations-engineer 、https://cloud.google.com/certification/cloud-architect 、https://cloud.google.com/certification/associate-google-workspace-administrator | 試験ガイド、版、料金、受験言語、有効期間、ベータ表記 | HTML | 毎週(版切替の検知) | 通年 | 上記7件は200で、titleも正しいことを確認。他のロールも `/learn/certification/<名前>` か `/certification/<名前>` の形(推測。ロール一覧ページのリンクは `/certification/cloud-engineer` などの形)。 |
| Google Cloud認定 FAQ(ヘルプ) | ヘルプ | https://support.google.com/cloud-certification/answer/9438208?hl=en | 再受験ポリシー、有効期間、キャンセル、ベータ、リタイアの扱い | HTML | 毎月 | 通年 | 200確認。ヘルプ全体は https://support.google.com/cloud-certification 。日本語版は `hl=ja` を付ければあるはず(未確認)。 |
| Google Cloud 認定 コミュニティ | フォーラム | https://discuss.google.dev/tags/c/google-cloud/14/certification | 認定に関するユーザーの話題、公式のお知らせが載ることがある | HTML | 毎週 | 通年 | 200確認。公式情報の一次源ではない。 |
| ベータ試験・リタイア試験の専用ページ | - | (専用URLは見つからず) | - | - | - | - | 次のURLはすべてソフト404だった: `/learn/certification/beta-exams`、`/learn/certification/retired-exams`、`/learn/certification/faq`、`/learn/certification/exams`、`/learn/certification/guides`、`/learn/certification/google-cloud-certification-news`。ベータは個別試験ページ・ブログ・Skills Boostのベータ案内で出るはず(推測)。リタイアは個別ページの表記と一覧からの消滅で検知する。 |
| Google Cloud Skills Boost / Google Skills | 学習・特典 | https://www.skills.google/ (旧 https://www.cloudskillsboost.google/) | 学習パス、認定特典(割引バウチャー、特典プログラム)、バッジ | JS描画想定 | 毎週 | 通年。年度のプログラム特典は期間あり | curlでは403(ボット遮断)。ブラウザ描画の自動操作が要る。公式一覧 https://www.skills.google/paths へのリンクはロール一覧に載っている。特典ページの正確なURLは未確認。 |
| Google Cloud 認定バウチャー・キャンペーン | キャンペーン | (専用の定常URLなし。次の経路で拾う) 公式ブログ https://cloud.google.com/blog/ja/topics/training-certifications 、英語 https://cloud.google.com/blog/topics/training-certifications/ 、Skills Boost | 割引、再受験無料、Next参加者特典、Skills Boost特典 | ブログ/JS描画 | 毎週 | Google Cloud Next(2026は4月13–15日 ラスベガス)前後、年末の学習キャンペーンが多い(推測) | 定常ページは確認できなかった。ブログを毎日見て、本文を判定させる運用が現実的。 |
| Google Cloud Next | イベント | https://cloud.withgoogle.com/next | 開催日、登録、特典 | HTML/JS描画 | 毎月 | 4月(2026は4/13–15)。2027回は https://reg.googlecloudevents.com/flow/googlecloud/next27/vegas/page/home にリダイレクトされた | 認定特典が付くことがある。2027年の日付は未確認。 |
| Cloud career certificates | 認定(学習者向け) | https://cloud.google.com/learn/certificates | Coursera連携のキャリア証明書 | HTML | 毎月 | 通年 | 200確認。 |

## 2. 公式ブログ(日本語)とRSS

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Google Cloud 公式ブログ 日本語 全体RSS | RSS | https://cloudblog.withgoogle.com/ja/rss/ | 日本語ブログの全記事(2026-12-18付の記事まで取得) | RSS(application/xml) | 毎日 | 通年 | 唯一、XMLが返ることを確認できた日本語フィード。トピック別ではないので、AI側で「認定」「Top Engineer」などのキーワード抽出が要る。 |
| トレーニングと認定(日本語ブログのカテゴリ) | ブログ | https://cloud.google.com/blog/ja/topics/training-certifications | 認定・学習の日本語記事 | HTML | 毎週 | 通年 | 200確認(titleは「Google Cloud 公式ブログ」)。専用RSSは確認できず。 `/rss` を付けるとHTMLが返るだけだった。 |
| パートナー(日本語ブログのカテゴリ) | ブログ | https://cloud.google.com/blog/ja/topics/partners | Top Engineer、パートナー表彰などの日本語記事 | HTML | 毎週 | 通年 | 200確認。専用RSSは未確認。 |
| 英語ブログ Training & Certifications | ブログ | https://cloud.google.com/blog/topics/training-certifications/ | 新設・更新・ベータ・Skills Boost特典の英語記事 | HTML | 毎週 | 通年 | 200確認。`/feed` `/rss` は取得時にHTMLが返った。 |
| 英語ブログ Partners RSS | RSS | https://cloud.google.com/blog/topics/partners/rss | パートナー関連の英語記事 | RSS | 毎週 | 通年 | 1回目の取得ではXML、再取得ではHTMLと結果が揺れた。使うときはContent-Typeを検査し、HTMLなら全体RSSに退避する設計にする。 |
| 日本語ブログ トップ | ブログ | https://cloud.google.com/blog/ja/ | 全記事 | HTML | 毎日 | 通年 | `https://cloud.google.com/blog/ja/feed` と `/rss` はHTMLを返した(RSSではない)。 |

## 3. 表彰・プログラム

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Google Cloud Partner Top Engineer(日本) 申込開始告知 | 表彰 | https://cloud.google.com/blog/ja/topics/partners/google-cloud-partner-top-engineer-2026 | 「2026」プログラムの申込開始(2025-08-21)。申込期間は2025-10-10まで、結果は2025-11-19ブログ、表彰式は11月下旬のPartner Forum | ブログ(HTML) | 毎週 | 6月に予告、8月下旬に申込開始、10月上旬に締切、11月に発表(2025年の実績) | 200確認。公式サイト本体のURLは本文からは取れず**未確認**。`/partners/top-engineer` などはソフト404。事務局: gcj-partner-top-engineer@google.com |
| Google Cloud Partner Top Engineer 2027 受賞者発表 | 表彰 | https://cloud.google.com/blog/ja/topics/partners/announcing-the-winners-of-the-google-cloud-partner-top-engineer-2027-award-program | 受賞者発表(2026-11-25)。2021年開始のプログラムと記載 | ブログ(HTML) | 毎週 | 上記と同じ。命名は「翌年の年号」(2026年発表=2027)。次回は「2028」の告知が6月ごろ出る見込み(推測) | 200確認。 |
| Google Cloud Partner Awards | 表彰 | https://cloud.google.com/partners/awards (https://cloud.google.com/awards/partners も同じページ) | 15部門の年次パートナー賞(Global/地域別/Training/Talent Development等)。「Partner Awards 2026」「2025 winners」「2024 winners」の切替表示 | HTML(約1MB、静的に取得可) | 毎月 | 年次。発表は年初〜春(推測。Next前後) | 200確認。 |
| Google Cloud Partner Network | パートナー | https://cloud.google.com/partners | パートナー向け総合入口 | HTML | 毎月 | 通年 | 200確認。パートナー限定の資料はログインが要る(推測)。 |
| Google Developer Experts(GDE) | 表彰 | https://developers.google.com/community/experts | プログラム概要。ディレクトリは https://developers.google.com/community/experts/directory | HTML | 毎月 | 通年(推薦随時、推測) | 200確認。`/community/gde` `/community/nominations` は404。 |
| Google Developer Program | プログラム | https://developers.google.com/profile/u/me 、https://developers.google.com/profile/badges 、https://cloud.google.com/innovators/innovatorsplus | バッジ、プラン、料金 | HTML/JS描画 | 毎月 | 通年 | `/innovators` は Google Developer Program にリダイレクトされた。`profile/u/me` はログイン前提(推測)。 |
| Google Cloud Champion Innovators | 表彰 | (https://cloud.google.com/innovators/champions と /innovators/championinnovators はどちらもソフト404) | - | - | - | - | 公式URLは**未確認**。現在はGoogle Developer Programの一部に統合された可能性(推測)。最新の公式ページを再確認すること。 |
| Rookie of the Year / Google Cloud Fellow / Ambassador | 表彰 | (公式ページは未確認) | - | - | - | - | 一時的に `/learn/certification/google-cloud-fellow` を試したがソフト404。Google Cloudの公式情報としては確認できなかった。Partner Awardsの部門に近い名称がないかは上の一覧ページで見る。Ambassadorは `developers.google.com/community/ambassadors` が404。 |
| Google Developers Certification | 認定(Developers側) | https://developers.google.com/certification | Associate Android Developer等のGoogle Developers認定 | HTML | 毎月 | 通年 | 200確認。現状の提供内容は未確認(終了しているものがある可能性、推測)。 |
| Grow with Google Career Certificates | 認定(他) | https://grow.google/certificates/ | IT Support、Data Analytics等のキャリア認定 | HTML | 毎月 | 通年 | 200確認。 |
| Google Developer Groups(コミュニティ) | コミュニティ | https://developers.google.com/community/gdg | イベント(関連のみ) | HTML/JS描画 | 毎月 | 通年 | 200確認。 |

## 4. Google Workspace 認定

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Associate Google Workspace Administrator | 認定 | https://cloud.google.com/certification/associate-google-workspace-administrator | 試験ガイド、版、料金 | HTML | 毎週 | 通年 | 200確認。Workspace認定はGoogle Cloud認定に統合されている。`workspace.google.com/training/certification` は404。 |

## 取り込みの難しい情報源
- Skills Boost / Google Skills(www.skills.google, www.cloudskillsboost.google): curlで403。ブラウザ操作が必要で、ログインの有無は未確認。キャンペーンの特典はここに出る可能性が高いので優先して調べ直す価値がある。
- 日本語のトピック別RSSはない(カテゴリURLの `/rss` `/feed` はHTMLを返す)。全体RSSの https://cloudblog.withgoogle.com/ja/rss/ を使い、本文は分類させる。
- Google系サイトはソフト404(HTTP 200で404本文)を返すため、HTTPステータスでリンク切れを判定できない。titleや本文長で判定する。
- 英語ブログのRSS(partners/rss)は応答が揺れる。Content-Typeの検査が要る。
- ベータ・リタイア・バウチャーに定常ページがなく、ブログとフォーラムの本文から文脈で拾うことになる。
- Champion Innovators、Rookie of the Year、Fellow、Ambassadorは公式URLが確認できていない。Top Engineerの公式サイト本体も同様。別途検索で確認すること。
