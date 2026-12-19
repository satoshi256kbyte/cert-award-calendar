# cert-award-calendar プロダクト概要と技術スタック(たたき台)

Spec Kitに渡す前のたたき台。プロダクト概要は `/speckit-constitution` と `/speckit-specify`、技術スタックは `/speckit-plan` の入力にする。品質ゲート(`/speckit-clarify`、`/speckit-checklist`、`/speckit-analyze`)は省略しない。

## 1. プロダクト概要

### 何か
IT資格と賞の予定を、ベンダーをまたいで1か所で見られるサービス。connpassの資格・賞版。

### 誰が使うか
- サーバーワークスのエンジニア(最初の利用者)
- 資格の取得や表彰の応募を後押しする人(上長、人材育成の担当)

### 解く困りごと
- 賞の締め切りがベンダーごとに違う季節にあり、気づくのが遅れる(例: AWSは冬〜春、Google Cloudは夏〜秋)。
- 試験の版の切り替え、終了、キャンペーンが予告なしに出る。
- 情報が各社のブログに散らばり、日本の表彰はAWS JAPAN APN ブログにしか出ない。

### 扱う予定の種類
試験日、申込期間、合格発表、賞の条件の発表、賞の申込期間、受賞者の発表、試験の版の切り替え、ベータ試験、試験の終了、新設、キャンペーン。

### MVPでできること
1. 決めた情報源を毎日見に行き、変わったページだけをAIに読ませて予定を取り出す。
2. 取り出した日付が根拠の文に書かれているかを確かめてから保存する。出典URLと根拠の文を必ず残す。
3. ブラウザで、一覧、カレンダー、絞り込み、文字の検索ができる。
4. 社内のIPから、ログインした人だけが見られる。

### MVPでやらないこと
- ログインと、人ごとの情報(フォロー、持っている資格)をサーバーに持つこと
- 言葉で聞く検索、MCPでの提供
- 社外への公開

## 2. 技術スタック

| 分野 | 採用 | 備考 |
| --- | --- | --- |
| 言語 | TypeScript | CDK、Lambda、エージェント、フロントを1つの言語にそろえる |
| ランタイム | Node.js 26 | AWS Lambdaで使える版は未確認。使えない場合はLambdaだけLambdaが対応する最新版にする |
| パッケージ管理 | pnpm(workspace)。Corepackで起動する | saving-money-runnerにそろえる。`package.json`の`packageManager`で版を固定、`.tool-versions`にも書く。`pnpm-workspace.yaml`の`allowBuilds`でビルドを許す依存を明示、`.npmrc`は`nodeLinker: isolated`。インストールは`corepack pnpm install --frozen-lockfile` |
| IaC | AWS CDK、CDK Blocks | CDK Blocksは2026-11-20にGA |
| IaCの検査 | cdk-nag | 警告を抑える場合は理由を残す |
| エージェント | Strands Agents TypeScript SDK、Amazon Bedrock AgentCore Runtime | AgentCore Browserは東京リージョン対応が未確認 |
| 実行の流れ | Amazon EventBridge Scheduler、AWS Step Functions、AWS Lambda | VPCに入れない |
| データ | Amazon S3(`events.json`、`snapshots/`、`state/`)、バージョニング有効 | DBは置かない |
| 配信 | Amazon CloudFront | |
| フロント | 静的なSPA。ReactとVite | |
| 認証 | CDK Blocksの認証のBlock | CloudFrontの前に置く |
| 文字の検索 | 一般的なライブラリ(MiniSearch、Fuse.jsなど) | 日本語の扱いを試して決める |
| ユニットテスト | Vitest(案) | ビジネスロジックは必須 |
| E2Eテスト | Playwright(画面)、AWS Emulator上でのパイプライン | 必須 |
| ローカルのAWS | AWS Emulator | Bedrock、AgentCoreを再現できるかは未確認。できない場合はAIの部分を差し替える |
| リンター・フォーマッター | Biome(TypeScript)案、markdownlint-cli2、shellcheck、actionlint、gitleaks | 必須。版は固定する |
| CI/CD | GitHub Actions(PRの品質ゲートと、パイプラインの起動)、AWS CodePipeline(品質ゲートとデプロイ) | 詳細は「CI/CDの流れ」。Actionsは最新版を使う |

### CI/CDの流れ

```mermaid
flowchart LR
  PR[PRの作成・更新] --> Q[Actions: 品質ゲート]
  M[mainで手動実行] --> D[Actions: パイプラインを起動]
  D --> P[CodePipeline]
  P --> PQ[CodeBuild: 品質ゲート]
  PQ --> PD[CodeBuild: デプロイ]
```

| きっかけ | 動くもの | AWSへの接続 |
| --- | --- | --- |
| PRの作成・更新 | Actionsの品質ゲート(リンター、フォーマッター、型検査、ユニットテスト、cdk synthとcdk-nag、AWS Emulator上のE2E) | しない |
| mainで手動実行(`workflow_dispatch`) | Actionsが、OIDCでロールを引き受け、CodePipelineを起動するだけ | OIDC |
| パイプラインの起動 | CodePipelineが、mainのソースを取り、品質ゲートを通してからデプロイする | パイプラインのロール |

- デプロイ用のワークフローは、mainのとき以外は動かさない(`if: github.ref == 'refs/heads/main'`)。
- CodePipelineは、pushでは自動で動かさない。起動はActionsからだけにする。
- パイプラインのソースは、AWS CodeConnectionsでGitHubのmainを取る。接続の承認は、最初に一度だけコンソールで人が行う。
- パイプライン自身のスタックは、最初に一度だけ手動でデプロイする(案)。CDK Pipelinesの自己更新を使うかは未決。

### OIDCのロール

- OIDCのプロバイダーとロールは、アプリとは別の独立したCDKアプリにする(例: `cdk/bin/github-oidc.ts`)。最初に一度だけ手動でデプロイする。
- AWSアカウントに、使い回せるOIDCのロールがすでにある場合は、このCDKアプリはデプロイしない。ロールのARNを、GitHubのシークレット(例: `AWS_ROLE_ARN`)に手動で設定する。
- GitHubのOIDCプロバイダーは、1つのアカウントに同じURLで1つしか作れない。プロバイダーだけがある場合は、既存のものを参照してロールだけを作れるようにする。
- ロールの信頼条件は、このリポジトリのmainに絞る。subクレームの形式(immutable subject claimsを含む)に注意する。
- ロールの権限は、このパイプラインの`codepipeline:StartPipelineExecution`と、実行状態を見る`codepipeline:GetPipelineExecution`だけにする。デプロイの権限は持たせない。

### ユニットテストの対象にするビジネスロジック(案)
- 取り出した予定の形をそろえる処理(日付、時刻帯、種類)
- 日付が根拠の文に書かれているかの確認
- ページが変わったかの判定
- 費用の上限に届いたときの打ち切りと、読めなかった情報源の持ち越し、持ち越した分を先に読む順番
- 絞り込みと検索の条件
- 試験の終了と賞の条件のつなぎ込み(例: 「全部持つ」が条件の賞に、終わる試験を知らせる)

## 3. 情報源の持ち方とメンテナンス(案)

### 持ち方
- 情報源の一覧は、リポジトリの `sources/sources.yaml` に置く。変更はPRで行い、レビューを通す。
- CIで、JSON Schemaによる形の検査をする。検査は自作せず、一般的なツール(check-jsonschema、ajv-cliなど)を使う。
- デプロイのときに、S3へ置く。収集のバッチはS3の写しを読む。

1件の項目(案):

| 項目 | 例 |
| --- | --- |
| `id` | `aws-apn-japan-tips` |
| `name` | AWS JAPAN APN ブログ APN_Japan_TIPS |
| `vendor` | `aws` |
| `kinds` | `[award]` |
| `url` | 一覧や記事のURL |
| `feed` | RSSのURL(あれば) |
| `fetch` | `rss`、`html`、`json`、`browser` のどれか |
| `frequency` | `daily`、`weekly`、`monthly` |
| `status` | `active`、`paused`、`retired` |
| `last_verified` | 人が最後に確かめた日 |
| `notes` | ソフト404に注意、など |

### メンテナンス
1. 自動の見張り: 収集のバッチが、情報源ごとに結果を記録する。次のどれかが続いたら、GitHubのIssueを自動で作る。
   - HTTPのエラー(403、404、接続できない)
   - ソフト404(200なのに中身が「ページが見つかりません」)
   - RSSのはずがHTMLが返る
   - 決めた期間、一度も変わらない
   - AIが予定を1件も取り出せない
2. 新しい情報源の候補: AIが記事の中で新しい表彰やプログラムを見つけたら、候補としてIssueを作る。情報源には自動で足さない。人がPRで足す。
3. 定期の見直し: 四半期に1回、`last_verified` が古いものを人が確かめる。

## 4. 決めたこと(2026-12-19、兼安さんの回答)

| 番号 | 決めること | 答え |
| --- | --- | --- |
| 1 | 使う人 | サーバーワークスだけ |
| 2 | 社内だけに見せる方法 | CloudFrontの前に認証を置く。仕組みはCDK Blocksの認証のBlock |
| 3 | フロント | ReactとVite |
| 4 | デプロイ先のリージョン | 東京(ap-northeast-1) |
| 5 | 予定の時刻帯 | 日本時間だけで持つ |
| 6 | AIが取り出した予定の人による確認 | 入れない。すぐに載せる。出典URLと根拠の文は必ず付ける |
| 7 | AIの費用の上限 | 1日に1ドルまで。超えたら、その日の収集を止める。読めなかった情報源は、次の回の収集に回し、次の回は先に読む。持ち越しの一覧はS3(例: `state/pending.json`)に置く。当面はこの作りで足りる(情報源は毎日は変わらないため) |
| 8 | パイプライン自身の更新 | CDK Pipelinesの自己更新。pushでは動かさず、起動はActionsからだけ |

### 確かめたこと(2026-12-19)
- AgentCoreは東京リージョンで使える。コントロールプレーンとデータプレーンのエンドポイントがap-northeast-1にある([エンドポイント一覧](https://docs.aws.amazon.com/general/latest/gr/bedrock_agentcore.html))。Runtimeのインスタンスは2026年8月のGAで東京を含む([発表](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-bedrock-agentcore-runtime-instances-generally-available/))。Browserも東京を含む([発表](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-bedrock-agentcore-browser-profiles))。
- CDK Blocksの`Auth` Blockは、APIのメソッドを守る仕組み。静的なファイルは守らない。セッションはHTTP-onlyのクッキー。`auth.protect`で包んだメソッドは、サインインしていないと401を返す([Auth Block](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-authentication.html))。
- 静的なSPAは、CDK Blocksの`Hosting`でCloudFrontとS3に置ける。HostingはAPIと認証のパスもCloudFrontの後ろに通す([Hosting](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-hosting.html))。
- 社内のIdPを使う場合、公式は`store: 'builtin'`とOIDCを勧めている。Cognitoのユーザープールを作らず、手元では`stubIdp()`で試せる。

### 守り方(2026-12-19に決定)
| 守る対象 | 守り方 |
| --- | --- |
| 画面(CloudFront) | MVPではIPで絞らない(2026-12-19に決定)。画面はログインしないとデータを出さない(CDK BlocksのAuth Block)。IPで絞るときは、あとからAWS WAFを足す |
| API | CDK BlocksのAuth Blockの`auth.protect`で守る |
| `events.json` | CloudFrontで直接は配らない。守ったAPIがS3から読んで返す |

- CDK BlocksのHostingは、`frontDoor.features.waf`でWAFを付けられる。既存のWeb ACLをARNで付けることもできる。CloudFront用のWeb ACLはus-east-1に置く。
- 画面のファイル(HTML、JavaScript)そのものは、ログインしなくても社内のIPからは取れる。中身はただの画面で、予定のデータは入っていない。ファイルの取得までログインで止めるには、CloudFrontのエッジで動く関数が要り、Auth Blockのセッションをそこで確かめる仕組みは用意されていない。
- icsの購読は作らない(不要と決定)。

### WAFの費用
- 2027年2月1日から、WAFの料金は「守るリソースごとの時間あたりの料金」「調べたリクエストの数」「上位の保護の分」の3つになる([公式ブログ](https://aws.amazon.com/blogs/security/introducing-aws-waf-simplified-pricing/))。
- CloudFrontの定額プランのFreeプランは、月100万リクエスト未満なら1つのディストリビューションあたり月0ドルで、WAFを含む(同上)。社内の利用ならこの範囲に収まる見込み。ただし、FreeプランでIPのルールを自由に書けるか、CDK BlocksのHostingと組み合わせられるかは未確認。

### まだ確かめていないこと
- 社内のIdP(OIDCかSAMLか、どのサービスか)。
- CloudFrontのFreeプランで、IPで絞るルールを使えるか。CDK BlocksのHostingと一緒に使えるか。
- 社内のIPの一覧(どこから接続するか。VPNを含むか)。
- AWS Emulatorが、BedrockとAgentCoreを再現できるか(参考のoddspark-inspecは、まだ読めていない)。
- AWS LambdaでNode.js 26を使えるか。
- 1日1ドルの上限を、どの数字で測るか(呼び出しのトークン数から計算するか、請求のデータを見るか)。
