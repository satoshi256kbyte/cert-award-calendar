# Research: IT資格と賞のカレンダー(MVP)

調査日: 2026-12-20。版や上限の数字は、調査時点の公開情報による。
「実装時の確認」とした項目は、公開情報で確かめられていない。実装の最初のスパイクで確かめる。

## R-01 収集の流れ

- **Decision**: EventBridge Scheduler(毎日3:00 JST)から Step Functions(Standard)を起動する。
  Mapで情報源を1件ずつ処理し(`MaxConcurrency: 1`)、取得Lambda、差分の判定、AgentCore Runtime、
  検証と書き込みLambdaの順に流す。
- **Rationale**: 収集は同時に1つ(FR-009)。1件ずつの処理にすると、失敗した情報源だけを持ち越せる。
  Standardは実行履歴が残り、運用の確認に使える。
- **取得の規則(FR-021)**: 取得Lambdaは、次を守る。
  - `https` だけを許し、ホストが情報源の `allowed_domains` に一致するものだけに接続する。
  - 名前を引いた結果のIPが、プライベート、ループバック、リンクローカル(メタデータのアドレスを含む)なら接続しない。
  - 転送(リダイレクト)は自動で追わず、1回ごとに同じ検査をして、回数に上限を置く。
  - 応答の大きさとタイムアウトに上限を置き、超えたら異常として扱う(FR-016)。
- **Alternatives**: Lambda1つに全部を入れる案は、15分の上限と、失敗の切り分けで退けた。
  Express Workflowsは履歴が残らないので退けた。

## R-02 AIの実行基盤

- **Decision**: AgentCore Runtime(コンテナ、ARM64)で、Strands Agents TypeScript SDKのエージェントを動かす。
  Bedrockの呼び出しだけを許可し、S3とGitHubの権限は持たせない。
  AI抽出は、情報源ごとに1回(複数の項目をまとめて渡す)とする。
- **Rationale**: FR-020のとおり、AIを動かす部分から書き込みの権限を切り離す。
  東京で利用でき、L2は `aws-cdk-lib/aws-bedrockagentcore` にある。
  同期の呼び出し(InvokeAgentRuntime)は15分まで。`runtimeSessionId` は33文字以上が要る。
- **Alternatives**: AgentCore Browserは、MVPの情報源がRSSだけなので使わない。
  LambdaからBedrockを直接呼ぶ案は、権限の分離が弱いので退けた。
- **実装時の確認**: AgentCoreのコンテナでNode.js 26のイメージが使えるか。
  使えない場合は、Constitutionの規定(Lambdaだけ対応する版)の考え方に合わせ、
  コンテナはNode.js 24で作る案がある。ただし、Constitutionの例外は「Lambdaだけ」なので、
  先にConstitutionを変える(コンテナも対象にする。PATCHかMINOR)。変えるまでは、この案を採用しない。Strandsの使用量(トークン数)の取り方と構造化出力のAPI。

## R-03 データの保管

- **Decision**: 単一の `snapshot.json`(予定と収集の状態を同じファイルに入れる)をS3のバージョニングで保持する。
  書き込みは情報源ごとに順次行う。旧版は90日で失効させる。
- **Rationale**: FR-018のとおり、予定と収集の状態を同じ時点に戻せる。
  数千件のJSONは数MBで、1ファイルで足りる。
- **書き込みの競合**: `snapshot.json` を書くのは、検証と書き込みLambdaと、Issueの記録を残す処理(watchdogを含む)である。
  収集は同時に1つだが、watchdogは別のSchedulerから動く。
  すべての書き込みは、S3の条件付き書き込み(`If-Match`にETag)で行い、失敗したら読み直してやり直す。
- **Alternatives**: 予定と状態を別ファイルにする案は、戻すときに時点がずれるので退けた。
  DynamoDBは、Constitution Vに反する。

## R-04 画面へのデータの渡し方

- **Decision**: `listEvents` APIが `snapshot.json` から予定だけを返す(収集の状態は返さない。FR-001)。
  1ページは約1000件か4MBまで。
- **Rationale**: Lambdaの応答は6MBまでと推測される。余裕を持たせる。
  CloudFrontから直接配らない(Constitution IV)。
- **実装時の確認**: API Blockの応答の上限、ストリーミングの要否。

## R-05 検証(根拠の照合)

- **Decision**: AIの出力を、検証と書き込みLambdaで、取得した原文と照らす。
  根拠の文が原文に含まれるか、日付の書き方が根拠の文に含まれるかを確かめる(FR-012)。
  全角と半角、年の省略、和暦はそろえてから比べる。通らない予定は保存しない。
- **Rationale**: Constitution I。AIの出力を信用せず、機械で確かめる。
- **Alternatives**: AIに自己検証させる案は、確かめにならないので退けた。

## R-06 異常の検知と知らせ

- **Decision**: 別のEventBridge Schedulerが、watchdog Lambdaを動かし、24時間成功がなければ検知する。
  知らせはGitHub App(Issues: write、このリポジトリだけ、秘密鍵はSecrets Manager)で、その都度トークンを取って作る。
  重複は、ラベルと一覧の取得で防ぐ。1日の上限を置く。
- **Rationale**: GitHub Appのトークンは1時間で切れる。PATは最大366日で、権限の範囲も広い。
- **Alternatives**: PATは退けた。メールやSlackは、MVPの外。

## R-07 認証

- **Decision**: CDK BlocksのAuth Blockを使う。`emailPassword: { selfSignUp: false }`、
  `mfa: { mode: 'required', types: ['TOTP'] }`、`passwordPolicy.minLength: 12`、
  `validateUser` で招待時のドメインを確かめる。標準のメールは1日50通までなので、SESに切り替える。
- **Rationale**: Constitution IVとFR-002に合う。
- **招待のドメイン確認**: FR-002は、確認をサーバー側で行うとしている。
  `packages/ops` の `invite` の検査は運用者の手元のコードなので、それだけではサーバー側の確認にならない。
  管理者による `AdminCreateUser` で、`validateUser` やCognitoのトリガーが呼ばれるかを、最初のスパイクで確かめる。
  呼ばれない場合は、招待の権限を持つロールを小さくし、仕様を「運用者の手元の確認」に直すかを確認する。
- **実装時の確認**: FR-002の「5回続けて失敗したら一時的に止める」は、Auth Blockに設定項目がない。
  Cognitoの標準の挙動(連続失敗で一時的に止める。回数と時間は公開情報で確かめられていない)に頼る。
  仕様(FR-002)は、標準の一時停止に従うと直した。回数と時間は、スパイクで確かめて記録する。

## R-08 テストとAWS Emulator

- **Decision**: ユニットは `core` に集中させる。画面のE2EはPlaywrightで、パイプラインのE2EはEmulator上で動かす。
  BedrockとAgentCoreは偽物に差し替え、差し替えた範囲をテストの説明に書く(Constitution II)。
- **Rationale**: Emulator v1.0.1336はIAMのポリシーを評価しない。CloudFormation経由の再現度も低い(全体で36%)。
  CDK BlocksのEmulator対応は計画中。リージョンは `us-east-1` 固定の扱いになる。
- **実装時の確認**: Lambda Node.js 26がEmulatorで動くか。参考にするよう言われた
  `serverworks-annex/oddspark-inspec` は、権限の都合で読めていない。読めるようになったら、使い方を合わせる。

## R-09 費用

- **Decision**: 既定のモデルは `jp.anthropic.claude-haiku-4-5-20251001-v1:0`。
  新しいモデル(Haiku 5.5)との比較評価を、実装の計画に入れる。
  費用は、トークン数と単価、実行時間と単価から見積もる。呼ぶ前に、残りが次の1回の最大の費用以上かを確かめる。
- **費用の確認(SC-005)**: AIを動かす資源(AgentCore Runtime、Bedrockの呼び出しのロール)に、費用の分類用タグを付ける。
  月に1回、このタグで請求の記録を絞り、見積もりの合計と比べる。タグはCDKのスタック全体に付け、有効化は実装時に確かめる。
- **Rationale**: 調査時点の仮置きの前提で、Haiku 4.5は月に約18米ドル、Haiku 5.5は約1.8米ドル。
  AgentCoreの東京のRuntime料金は月に約0.1米ドルで、費用の大半はトークン代になる。
- **実装時の確認**: モデルの単価、`jp.` と `global.` のどちらの推論プロファイルを使うか。

## R-10 画面の検索

- **Decision**: MiniSearch 7.2.0に、2-gramのtokenizeを渡す。名前(日本語と原文)と根拠の文を対象にする。
- **Rationale**: 日本語の言葉の一部で探せる(FR-007)。ブラウザの中で動く(Constitution V)。
- **Alternatives**: サーバー側の検索は、書き込みと運用が増えるので退けた。

## R-11 情報源の一覧

- **Decision**: `sources/sources.yaml` をyaml 2.9.1で読み、zod 4で検査する。JSON Schemaは `z.toJSONSchema` で生成する。
  RSSはfeedsmith 3.1.0で読む。
- **Rationale**: 形の定義を1か所にまとめ、CIで検査する(FR-010)。

## R-12 デプロイの仕組みの分け方

- **Decision**: OIDCのロール、CodePipeline(CDK Pipelinesの自己更新)、デプロイ用のActionsは、
  別機能 `002-delivery-pipeline` に分ける。本機能は、PRの品質ゲートのActionsだけを含む。
- **Rationale**: OIDCロールは使い回す可能性があり、独立したIaCにする(Constitution開発の流れの6)。
  アプリの機能と、配る仕組みを分けると、仕様と検証が小さくなる。
- **注意**: この分け方は、利用者の確認が要る。確認が取れるまでは暫定とする。
  分けない場合は、本機能の仕様に、デプロイの要求を足す。

## R-13 仕様との食い違い

- FR-002の「5回で止める」は、R-07のとおり、設定できない。
- FR-002の招待と無効化は、Auth BlockのCLIにない(`add-to-group` などだけ)。
  Cognitoの AdminCreateUser、AdminDisableUser、AdminUserGlobalSignOut を使う小さなスクリプトで行う(`packages/ops`)。

## 実装時の確認(まとめ)

0. S3の条件付き書き込み(`If-Match`)が、版管理つきのバケットとEmulatorで動くか。
1. Auth Blockが、pnpmとcdk-nagの検査に合うか。
2. Auth BlockのDynamoDBのセッション表を消せるか。
3. AgentCoreのコンテナのNode.js 26。
4. Strandsの使用量と構造化出力のAPI。
5. Lambda Node.js 26のEmulator対応。
6. `us-east-1` のbootstrapが要るか(HostingのCloudFront関連)。
7. Cognitoの連続失敗の挙動。
8. 管理者による招待(`AdminCreateUser`)で、サーバー側のドメイン確認が働くか。
