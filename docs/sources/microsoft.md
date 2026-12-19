# Microsoft 情報源一覧(調査日 2026-12-19)

確認方法: curlでHTTPステータスと形式を確認した。「確認済」はHTTP 200で内容を確認できたもの。リダイレクトした場合は最終URLを書いた。

## 認定(Azure/AI/セキュリティ/Power Platform/M365)

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Skills Hub Blog(Microsoft Learn/認定の公式ブログ) | ブログ/RSS | https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=skills-hub-blog | 認定の新設・更新・終了、ベータ試験、キャンペーンの告知。月次の「Microsoft Credentials Roundup」(最新は2026年12月号)がある | RSS(英語) | 毎日(RSS差分検知) | 通年。Roundupは毎月 | 確認済(RSS 2.0, 200)。ブログのHTML(https://techcommunity.microsoft.com/category/skills-hub/blog/skillshubblog)はログイン画面にリダイレクトされるため、RSSを使う。日本語版は未確認 |
| 認定一覧(日本語) | 認定カタログ | https://learn.microsoft.com/ja-jp/credentials/ | 認定・試験の一覧。https://learn.microsoft.com/ja-jp/credentials/certifications/ は上記へリダイレクトする | HTML(一部JS描画の可能性) | 毎週 | 通年 | 確認済 |
| 認定カタログAPI | API | https://learn.microsoft.com/api/catalog/?type=certifications | 認定153件のJSON(uid、title、subtitle等)。AIを動かさず差分検知できる | API(JSON) | 毎週 | 通年 | 確認済(200, application/json)。試験日は載らない。終了日や新設日のフィールドの有無は未精査。`type=examinations`は400で使えない。公式に文書化されたAPIかは未確認 |
| 認定の終了(リタイア)一覧 | 終了 | https://learn.microsoft.com/ja-jp/credentials/support/credential-retirement | 終了予定の認定・試験と終了日 | HTML | 毎週 | 通年。終了は各月末が多い(推測) | 確認済。旧URL(.../certifications/retired-certifications)はここへリダイレクトする |
| ベータ試験について | ベータ | https://learn.microsoft.com/ja-jp/credentials/support/about-beta-exams | ベータ試験の仕組みと条件。個別のベータ告知は載らない | HTML | 毎月 | 通年 | 確認済。個別のベータ試験はSkills Hub Blog RSSと各試験ページで検知する |
| 試験ページ(例: AI-901) | 試験 | https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-901/ | 試験の概要、更新日、「Exam updates」欄(版の切り替え日) | HTML | 毎週 | 版の切り替えは年に数回 | 確認済(200)。試験ごとのURL形式は `/credentials/certifications/exams/<試験コード>/`。AI-901が実在するかは200で確認したが、内容は未精査 |
| 認定の更新(更新評価) | 更新 | https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification | 更新評価の期間(有効期限の6か月前から)と手順 | HTML | 毎月 | 通年 | 確認済。ja-jp版は未確認 |
| Pearson VUEでの予約 | 試験日/申込 | https://learn.microsoft.com/ja-jp/credentials/certifications/schedule-through-pearson-vue | 申込手順。個別の試験日程(座席)はPearson VUEのログイン後の画面で、取り込めない | HTML | 毎月 | 通年(随時受験) | 確認済。試験日は固定でなく随時のため、カレンダーには載せにくい |
| 練習評価 | 補助 | https://learn.microsoft.com/en-us/credentials/certifications/practice-assessments-for-microsoft-certifications | 練習評価の提供対象 | HTML | 毎月 | 通年 | 確認済(優先度は低い) |
| Applied Skills | 認定(実技) | https://learn.microsoft.com/ja-jp/credentials/applied-skills/ | Applied Skillsの一覧と新設 | HTML | 毎週 | 通年 | 確認済 |
| Microsoft Learn Blog(Tech Community) | ブログ/RSS | https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=MicrosoftLearnBlog | Learn全般のお知らせ | RSS(英語) | 毎週 | 通年 | RSSは200を返すが中身が「Resource Not Found」。**使えない** |

## キャンペーン

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cloud Skills Challenge(日本語) | キャンペーン | https://learn.microsoft.com/ja-jp/training/challenges | チャレンジの一覧、期間、特典(無料バウチャー・割引が付く回がある) | HTML(JS描画の可能性。未精査) | 毎週 | Microsoft Ignite(11月)・Build(5月)前後に多い(推測) | 確認済(200)。en-us版 https://learn.microsoft.com/en-us/training/challenges も200 |
| 試験割引・バウチャー | キャンペーン | 専用の恒久ページは確認できず | 割引・再受験無料(Exam Replay等)の告知 | — | — | — | 候補にした .../exam-discounts は ja-jp/en-us とも404。Skills Hub Blog RSSと各キャンペーンのページで検知する。公式の一覧ページは未確認 |

## 表彰

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Microsoft MVP Program(日本語) | 表彰 | https://mvp.microsoft.com/ja-JP | 制度概要。MVPの任期は年次で、7月1日から(推測。公式の記載は未確認) | HTML(SPA、JS描画) | 毎月 | 通年。任期更新は四半期ごとに通知(推測) | 確認済(200)。本文はJS描画で、curlでは meta 情報しか取れない |
| MVP 推薦(Nominations) | 表彰/申込 | https://mvp.microsoft.com/en-US/mvp/nominations | 推薦の手順 | HTML(SPA) | 毎月 | 通年(随時推薦) | 確認済(200)。JS描画 |
| Microsoft Learn Student Ambassadors | 表彰/プログラム | https://mvp.microsoft.com/studentambassadors | 参加の案内と募集 | HTML(SPA) | 毎月 | 不明 | 確認済。https://studentambassadors.microsoft.com/ から転送される。募集時期は未確認 |
| GitHub Stars | 表彰 | https://stars.github.com/ | プログラム概要。推薦: https://stars.github.com/nominate | HTML | 毎月 | 不明(推薦は随時のはず。推測) | 確認済(200)。推薦期間の記載は未精査 |
| Microsoft Partner of the Year Awards | 表彰 | https://partner.microsoft.com/ja-jp/partnership/awards および https://partner.microsoft.com/en-us/community/awards | ファイナリスト、受賞者、申込期間 | HTML | 毎月 | 申込は春〜初夏、発表は7月〜(推測) | **未確認**: 両URLとも接続できなかった(HTTP 000。環境側の制限の可能性)。別の経路での確認が必要 |
| Microsoft Top Partner Engineer Award | 表彰 | 公式ページを特定できず | — | — | — | — | **未確認**。独立した公式ページは確認できなかった。日本のパートナー向け情報は https://www.microsoft.com/ja-jp/biz/partner/ にあるはずだが403(botを遮断) |

## GitHub認定

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GitHub Learn(認定) | 認定 | https://learn.github.com/certifications | GitHub認定(Foundations/Actions/Admin/Advanced Security/Copilotなど)の一覧 | HTML(JS描画の可能性あり) | 毎週 | 通年 | 確認済(200)。https://resources.github.com/learn/certifications/ と https://examregistration.github.com/ はここへ転送される。認定名は推測で、ページでは未精査。https://github.com/certifications は404 |
| GitHub Changelog | ブログ/RSS | https://github.blog/changelog/feed/ | GitHub製品・認定の更新情報。認定の新設も載る場合がある | RSS(英語) | 毎日 | 通年 | 確認済(RSS 2.0)。認定以外の更新が大半なので、フィルタが要る |
| GitHub Blog | ブログ/RSS | https://github.blog/feed/ | 全般 | RSS(英語) | 毎週 | 通年 | 確認済 |

## 公式ブログ・ニュース(日本語を優先)

| 名前 | 種類 | 情報源URL | 何が載るか | 形式 | 頻度 | 1年の時期 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Azure Blog | ブログ/RSS | https://azure.microsoft.com/en-us/blog/feed/ | Azureの発表。https://azure.microsoft.com/ja-jp/blog/ は英語版へリダイレクトされる(日本語版は無い) | RSS(英語) | 毎週 | 通年 | 確認済(RSS 2.0)。資格の情報は少ない |
| Azure Blog(Tech Community) | ブログ/RSS | https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=AzureBlog | Azure関連の記事 | RSS(英語) | 毎週 | 通年 | 確認済(RSS 2.0) |
| Azure Base(日本語) | ブログ | 特定できず | — | — | — | — | **未確認**。https://aka.ms/jpazurebase は短縮URLがBingへ転送され、実体を確認できなかった。https://zenn.dev/azure_base は404。Tech CommunityのAzureJapanBlog RSSは「Resource Not Found」で使えない。https://qiita.com/organizations/microsoft は200(日本語の技術記事。資格の予定は少ない見込み) |
| Microsoft Partner Center お知らせ | お知らせ | https://learn.microsoft.com/ja-jp/partner-center/announcements/ | パートナー向けの変更(Partner of the Year関連の告知が載る場合がある) | HTML(月別ページ) | 毎月 | 通年 | 確認済(200)。en-us版も200。パートナー向けの告知は英語版が先に出る(推測) |
| Microsoft Source Asia 日本 / News Center Japan | ニュース | https://news.microsoft.com/ja-jp/ (RSS: https://news.microsoft.com/ja-jp/feed/) | 日本向けのニュースリリース | HTML/RSS(想定) | 毎週 | 通年 | **取り込み不可**: 本ページ・RSSとも403(bot遮断)。https://blogs.microsoft.com/ja/feed/ も403 |
| Azure SDK Blog | ブログ/RSS | https://devblogs.microsoft.com/azure-sdk/feed/ | SDKのリリース | RSS | — | — | 確認済だが、資格の情報は無いので対象外。https://devblogs.microsoft.com/ja/ は404 |

## 取り込みの難しい情報源

- JS描画(SPA): MVPの各ページ(mvp.microsoft.com)、Student Ambassadors。curlでは本文を取れないため、ブラウザ描画(Playwright等)が要る。
- bot遮断(403): news.microsoft.com/ja-jp、blogs.microsoft.com/ja、microsoft.com/ja-jp/biz/partner、microsoft.com/en-us/learning。UAを変えても通らなかった。取り込めるかは未確認。
- 接続できない: partner.microsoft.com(Partner of the Year)。この調査環境からは接続不能。実運用の環境で再確認が要る。
- ログイン: Tech Communityのブログ本体(HTML)はログイン画面に転送される。RSSなら取れる。Pearson VUEの試験日程・予約状況はログイン後の画面。
- 日本語のRSSが無い: 認定の公式更新は英語のSkills Hub Blog RSSが中心。日本語の更新は learn.microsoft.com/ja-jp の各ページ差分で検知する。
- 優先度の高い自動検知の組み合わせ: (1)Skills Hub Blog RSS (2)カタログAPIの差分 (3)credential-retirementページの差分 (4)Cloud Skills Challengesページの差分 (5)GitHub Changelog RSS(認定の語でフィルタ)。
