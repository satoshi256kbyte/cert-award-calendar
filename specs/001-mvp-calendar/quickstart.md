# Quickstart: 開発の手順

実装後に、この手順で動かせる状態を目標とする。コマンド名は実装の工程で確定する。

## 準備

```bash
corepack enable
pnpm install --frozen-lockfile
```

Node.jsとpnpmの版は、`.tool-versions` と `packageManager` で固定する。

## 品質ゲート(PRと同じ)

```bash
pnpm lint          # Biome
pnpm typecheck     # tsc
pnpm test          # Vitest(ユニット)
pnpm build
pnpm cdk synth     # cdk-nagを含む
```

文書は、markdownlint-cli2、シェルはshellcheck、ワークフローはactionlint、秘密情報はgitleaksで検査する。
合否は、終了コードで判定する。

## 画面のローカル開発

```bash
pnpm --filter web dev
```

予定のデータは、テスト用のJSONを返す偽のAPIで用意する。

## E2Eテスト

```bash
pnpm e2e:web        # Playwright。画面。幅375pxも含む
pnpm e2e:pipeline   # AWS Emulator上のパイプライン。BedrockとAgentCoreは偽物に差し替える
```

差し替えた範囲は、テストの説明に書く(Constitution II)。

## 確かめること

1. ログインしないと `GET /api/events` が `401` を返す(US1)。
2. 同じ情報源の写しで収集を2回動かすと、2回目はAIが呼ばれない(US2)。
3. 根拠の文が原文にない予定は保存されない(US2)。
4. 読めない情報源を含めて動かすと、Issueの下書きが作られる(US5)。
