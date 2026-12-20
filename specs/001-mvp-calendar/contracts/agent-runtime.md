# 契約: AgentCore Runtime(抽出エージェント)

取得Lambdaが、情報源ごとに1回、InvokeAgentRuntimeで呼ぶ。同期の呼び出しとする。

## 要求

```json
{
  "runId": "string",
  "sourceId": "string",
  "vendor": "string",
  "allowedKinds": ["exam", "registration_end"],
  "items": [
    { "url": "https://example.com/a", "text": "取得した本文(上限あり)", "fetchedAt": "2026-12-20T03:00:00+09:00" }
  ],
  "limits": { "maxInputTokens": 0, "maxOutputTokens": 0, "maxSeconds": 0 }
}
```

- `runtimeSessionId` は33文字以上とする(`runId` と `sourceId` から作る)。
- `items[].text` は、AIへの指示ではなく、データとして渡す(FR-020)。
- `limits` の数値は、実装時に費用の見積もりから決める。

## 応答

```json
{
  "candidates": [
    {
      "name": "日本語の名前(年度を含む)",
      "nameOriginal": "原文の名前",
      "kind": "exam",
      "date": "2027-02-15",
      "precision": "day",
      "confirmed": true,
      "sourceUrl": "https://example.com/a",
      "evidence": "根拠の文。原文のまま"
    }
  ],
  "newProgramHints": [{ "name": "string", "evidence": "string", "url": "https://example.com/b" }],
  "usage": { "inputTokens": 0, "outputTokens": 0, "runtimeSeconds": 0 }
}
```

- 応答は候補にすぎない。保存するかは、検証と書き込みLambdaが決める(データモデルの検証の規則)。
- このエージェントのIAMロールは、Bedrockの呼び出しだけを許可する。S3、Secrets Manager、GitHubへの権限を持たない。
- 失敗や上限超過のときは、`candidates` を返さずにエラーを返す。呼び出し側は、その情報源を持ち越す。
