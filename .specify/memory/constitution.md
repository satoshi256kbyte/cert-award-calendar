# cert-award-calendar Constitution

## Core Principles

### I. 出典と根拠を必ず残す

- 扱う情報は、公式に公開されている情報だけにする(MUST)。ログインが要るページの中身は取り込まない。
- 予定を1件保存するときは、出典のURLと、日付が書かれている根拠の文を必ず一緒に保存する(MUST)。
- AIが取り出した日付が根拠の文に書かれていない場合は、その予定を保存しない(MUST)。
- 人による確認の段階は置かない。そのかわり、画面には出典のURLと根拠の文を必ず出す(MUST)。
- 予定の時刻は日本時間だけで持つ(MUST)。

理由: 人の確認を挟まずにAIの結果を載せるため、利用者がいつでも原文で確かめられることが品質の前提になる。

### II. ビジネスロジックのユニットテストとE2Eテストを必須にする

- ビジネスロジックには、ユニットテストを必ず書く(MUST)。
  - 対象の例: 予定の形をそろえる処理、根拠の文との照合、ページの変更の判定
  - 対象の例: 費用の上限での打ち切りと持ち越し、絞り込みと検索の条件
- 画面と収集のパイプラインには、E2Eテストを必ず書く(MUST)。画面はPlaywright、AWSの部分はAWS Emulatorの上で動かす。
- AWS EmulatorでAmazon BedrockやAgentCoreを再現できない部分は、E2EでAIの呼び出しを差し替えてよい。差し替えた範囲は、テストの説明に書く(MUST)。
- スクリプトや文書の中身を読むテスト、自前の検査用シェルは作らない(MUST NOT)。

理由: 守るべきなのは業務の振る舞いで、検査のための検査は保守の負担を増やすだけになる。

### III. 品質ゲートを省略しない

- リンター、フォーマッター、型検査、ユニットテスト、E2Eテスト、`cdk synth`とcdk-nagを、すべての変更で通す(MUST)。
- 検査には一般的なツールを使い、版を固定する(MUST)。TypeScriptのリンターとフォーマッター、markdownlint-cli2、shellcheck、actionlint、gitleaks、JSON Schemaの検査ツールなど。
- 自前の検査は、一般的なツールで代えられない理由を記録できる場合だけ作る(MUST)。
- cdk-nagの指摘を抑える場合は、その理由をコードに残す(MUST)。
- 検査の合否は終了コードで判定する(MUST)。
- Spec Kitの品質ゲート(`/speckit.clarify`、`/speckit.checklist`、`/speckit.analyze`)は、機能ごとに必ず実行する(MUST)。

理由: AIに実装を任せる前提では、機械で確かめられる品質ゲートが唯一の歯止めになる。

### IV. 最小権限と認証

- 予定のデータは、ログインした人だけが見られるようにする(MUST)。APIはCDK BlocksのAuth Blockで守る。`events.json`をCloudFrontで直接配らない(MUST NOT)。
- MVPでは、IPによる制限は置かない。追加する場合はAWS WAFを使う。
- GitHub ActionsからAWSへはOIDCで接続する(MUST)。長期のアクセスキーは使わない(MUST NOT)。
- OIDCのロールの権限は、CodePipelineの起動と実行状態の参照だけにする(MUST)。デプロイの権限は、CodePipelineのロールだけが持つ。
- 秘密情報をコード、ログ、リポジトリに置かない(MUST NOT)。

理由: 社内向けの公開情報の集約でも、認証とデプロイの権限の境目は最初から崩さない。

### V. シンプルさと費用の上限

- データの置き場所はAmazon S3だけにする。データベースは置かない(MUST)。書き込みは収集のバッチだけが行う。
- AWS LambdaとAgentCoreはVPCに入れない。VPCエンドポイントとNAT Gatewayは作らない(MUST NOT)。
- 検索と絞り込みはブラウザの中で行う。
- AIの費用は1日1米ドルまでにする(MUST)。上限に届いたら、その日の収集を止め、読めなかった情報源を次の回に持ち越して先に読む。
- ページが変わったときだけAIを動かす(MUST)。
- 必要になるまで機能を足さない(YAGNI)。人ごとの情報をサーバーに持つ機能、言葉で聞く検索、icsの配信はMVPに入れない。

理由: 社内向けのMVPであり、運用の手間と費用を最小にすることが優先される。

## 技術スタックの制約

| 分野 | 採用 |
| --- | --- |
| 言語 | TypeScript |
| ランタイム | Node.js 26。AWS Lambdaが対応していない場合は、Lambdaだけ対応する最新の版 |
| パッケージ管理 | pnpm(Corepackで起動し、`packageManager`と`.tool-versions`で版を固定) |
| IaC | AWS CDK、CDK Blocks、cdk-nag |
| ローカルのAWS | AWS Emulator |
| エージェント | Strands Agents TypeScript SDK、Amazon Bedrock AgentCore Runtime、AgentCore Browser |
| 実行の流れ | Amazon EventBridge Scheduler、AWS Step Functions、AWS Lambda |
| データと配信 | Amazon S3(バージョニング有効)、Amazon CloudFront |
| 画面 | ReactとVite(静的なSPA)。CDK BlocksのHostingで配る |
| 認証 | CDK BlocksのAuth Block |
| リージョン | アジアパシフィック(東京)。CloudFront用のAWS WAFを使う場合だけ米国東部(バージニア北部) |
| CI/CD | GitHub Actions、AWS CodePipeline(CDK Pipelines) |

- 情報源の一覧は、リポジトリのYAMLで持ち、JSON Schemaで形を検査する(MUST)。変更はPRで行う。
- 情報源の異常(HTTPのエラー、ソフト404、形式の違い、長期間の無変化、予定が取れない)は、自動でGitHubのIssueにする。新しい情報源は人がPRで足す。

## 開発の流れと品質ゲート

1. 機能ごとに、Spec Kitの順番で進める。`/speckit.specify`、`/speckit.clarify`、`/speckit.plan`、`/speckit.checklist`、`/speckit.tasks`、`/speckit.analyze`、`/speckit.implement`。
2. 変更は作業ブランチで行い、mainへのPRで取り込む。mainへ直接pushしない(MUST NOT)。
3. PRの作成と更新で、GitHub Actionsが品質ゲートを実行する。AWSには接続しない。
4. デプロイは、mainで手動実行するワークフローから始める。ワークフローはOIDCでロールを引き受け、CodePipelineを起動するだけにする。
5. CodePipelineは、mainのソースで品質ゲートを通してからデプロイする。pushでは自動で動かさない。パイプラインはCDK Pipelinesの自己更新で更新する。
6. OIDCのプロバイダーとロールは、アプリと別の独立したCDKアプリにする。既存のロールを使う場合は、そのARNをGitHubのシークレットに手動で設定する。

## Governance

- この文書は、リポジトリの他の決まりより優先する。
- 変更はPRで行い、変更の理由をPRに書く。
- 版は次の決まりで上げる。原則の削除や意味の変更はMAJOR、原則や節の追加はMINOR、言い回しの修正はPATCH。
- 各PRのレビューでは、この文書に反していないかを確かめる。反する場合は、PRで理由を示し、先にこの文書を変える。
- 機能の仕様と計画は`specs/`に置き、`/speckit.analyze`でこの文書との食い違いを確かめる。

**Version**: 1.0.0 | **Ratified**: 2026-12-19 | **Last Amended**: 2026-12-19
