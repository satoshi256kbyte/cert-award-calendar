# Implementation Plan: IT資格と賞のカレンダー(MVP)

**Branch**: `001-mvp-calendar` | **Date**: 2026-12-20 | **Spec**: [spec.md](./spec.md)

**Input**: `/specs/001-mvp-calendar/spec.md`

## Summary

決めた情報源を毎日見に行き、変わったページだけをAIに読ませて、IT資格と賞の予定を取り出す。
予定は出典のURLと根拠の文つきで1つのJSONファイル(`snapshot.json`)に保存する。
社員は、Cognitoでログインしたあと、一覧、カレンダー、絞り込み、検索を、ブラウザの中だけで使う。

技術の方針は次のとおり。詳しい根拠は [research.md](./research.md) に書く。

- 収集は、EventBridge Scheduler、Step Functions、Lambda、AgentCore Runtimeの順に流す。
  AIを動かす部分(AgentCore Runtime)には、S3とGitHubへの書き込み権限を与えない。書き込みは別のLambdaが行う。
- データは、S3のバージョニングで版を残す。データベースは置かない。
- 検索と絞り込みは、MiniSearchと2-gramの分かち書きで、ブラウザの中で行う。
- 認証は、CDK BlocksのAuth Block(招待制、MFA必須)で行う。
- 本機能が作るのは、アプリ、収集のパイプライン、PRの品質ゲート(GitHub Actions)。
  デプロイの仕組み(OIDC、CodePipeline、デプロイ用のActions)は、別機能 `002-delivery-pipeline` に分ける(R-12)。

## Technical Context

**Language/Version**: TypeScript(strict)、Node.js 26。Lambdaが対応しない版になった場合は、Lambdaだけ対応する最新の版にする

**Primary Dependencies**:

- IaC: aws-cdk-lib 2.279以上、CDK Blocks(Auth、Hosting、API)、cdk-nag
- 収集: Strands Agents TypeScript SDK、feedsmith 3.1.0、yaml 2.9.1、zod 4
- 画面: React、Vite、MiniSearch 7.2.0
- 検査: Biome 2.6.11、Vitest 5.1.2、Playwright 1.66.1

**Storage**: Amazon S3のみ(バージョニング有効)。`snapshot.json` を1つ持つ。

**Testing**: Vitest(ユニット)、Playwright(画面のE2E)、AWS Emulator上のパイプラインのE2E

**Target Platform**: AWS(東京リージョン)。画面はブラウザ(パソコンと、幅375pxのスマートフォン)

**Project Type**: web-service(静的なSPA、API、収集のパイプライン)。pnpmのワークスペースで構成する

**Performance Goals**: ログイン後、数千件の予定の一覧が3秒以内に出る(SC-004)

**Constraints**: AIの費用は1日1米ドルまで。VPCとNATは使わない。書き込みは収集のバッチだけ

**Scale/Scope**: 情報源は10件から始める。予定は数千件まで。利用者は社員の少人数から数百人

## Constitution Check

事前の確認(Phase 0の前)と、事後の確認(Phase 1の後)の結果を並べる。

| 原則 | 事前 | 事後 | 根拠 |
| --- | --- | --- | --- |
| I. 出典と根拠 | 合格 | 合格 | 予定の形に `sources[]`(URL、根拠の文)を必須にし、検証Lambdaで原文との照合を行う(data-model、R-05) |
| II. テスト | 合格 | 条件つき合格 | ユニットとE2Eを置く。Emulatorで動かせない範囲(Bedrock、AgentCore、UIの一部)は、E2Eで差し替え、範囲をテストの説明に書く(R-08) |
| III. 品質ゲート | 合格 | 合格 | Biome、tsc、Vitest、Playwright、`cdk synth` とcdk-nag、markdownlint-cli2、actionlint、gitleaksを、PRで必須にする |
| IV. 最小権限と認証 | 合格 | 条件つき合格 | APIは401を返す。OIDCとデプロイは別機能にする。本機能にはAWSへ接続するActionsを置かない(R-12) |
| V. シンプルさと費用 | 合格 | 例外あり | S3だけの原則に対し、Auth BlockがDynamoDBのセッション表を作る。Complexity Trackingに記録する |

条件つき合格の解消は、実装の最初のスパイクで確かめる(research.mdの「実装時の確認」)。

AgentCoreのコンテナでNode.js 26が使えない場合は、技術スタックの制約(Lambdaだけ例外)に反する。
その場合は、先にConstitutionを変えてから、Node.js 24を使う(R-02)。

## Project Structure

### Documentation (this feature)

```text
specs/001-mvp-calendar/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── api.md
│   ├── agent-runtime.md
│   ├── sources-yaml.md
│   ├── issues.md
│   └── ops-commands.md
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
packages/
├── core/            # 予定の形、日付、照合、費用、差分の判定(ユニットテストの中心)
├── pipeline/        # Lambda(取得、検証と書き込み、watchdog、Issue作成)
├── agent/           # AgentCore Runtimeで動くStrandsのエージェント(コンテナ)
├── web/             # React + Vite のSPA(検索、絞り込み、カレンダー)
├── ops/             # 招待、無効化、前の版に戻す、のコマンド
└── infra/           # CDKアプリ(Auth/Hosting/API、Scheduler、Step Functions、S3、AgentCore)
sources/
├── sources.yaml     # 情報源の一覧
└── sources.schema.json   # zodから生成するJSON Schema
e2e/                 # Playwright と Emulator上のパイプラインのE2E
.github/workflows/   # PRの品質ゲート
```

**Structure Decision**: 業務の規則を `core` に集め、AWSとの接続は `pipeline` と `infra` に出す。
`EventStore`(データの保管)と `Extractor`(AIによる抽出)は `core` で口(ポート)として定め、
テストでは偽物に差し替える。

## Complexity Tracking

| 例外 | 必要な理由 | 退けた簡単な案 |
| --- | --- | --- |
| Auth BlockのセッションがDynamoDBを使う(Vの「S3だけ」の例外) | CDK BlocksのAuth Blockの内部実装で、利用者のデータではない。設定で消せるかは実装時に確かめる | Cognitoを素のCDKで組む。Auth Blockの制約と検査を自作することになり、保守が増える |
| CDKを2層(CDK Blocks、素のCDK)にする | Blocksは認証、配信、APIを持つが、Scheduler、Step Functions、AgentCoreは持たない | すべてを素のCDKで書く。Constitutionの「CDK Blocks採用」に反する |
| AIの実行基盤(AgentCore Runtime、コンテナ)を足す | Constitutionの技術スタックで定めている。AIの権限をS3とGitHubから切り離せる(FR-020) | Lambdaから直接Bedrockを呼ぶ。実行基盤は減るが、権限の分離が弱まる |
| 画面のE2EがEmulatorで動かない部分がある | CDK BlocksのEmulator対応は計画中で、CloudFormation経由の再現度が低い | 全部を実AWSで試す。費用とデプロイの手間が増える |
