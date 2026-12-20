# 契約: 運用のコマンド(`packages/ops`)

管理画面は作らない(仕様のAssumptions)。運用する人は、次のコマンドを使う。
実行にはAWSの資格情報が要る。資格情報は、運用する人が自分の手元で用意する。

| コマンド | 内容 | 使うAPI |
| --- | --- | --- |
| `invite <email>` | 利用者を招待する。メールのドメインが許可と完全に一致しなければ拒否する(手元の確認。サーバー側の確認はresearch.md R-07の確認項目) | Cognito AdminCreateUser |
| `reinvite <email>` | 招待の期限(7日)が切れた人を、招待し直す | Cognito AdminCreateUser(再送) |
| `reset-mfa <email>` | 端末をなくした人の多要素認証の登録をやり直させる | AdminSetUserMFAPreference など(実装時に確認) |
| `disable <email>` | 利用者を無効にし、サインインしているセッションを失効させる | AdminDisableUser、AdminUserGlobalSignOut |
| `rollback <versionId>` | `snapshot.json` を前の版に戻す。予定と収集の状態が同じ時点に戻る | S3のCopyObject(版を指定) |
| `list-versions` | 戻せる版の一覧(90日以内)を出す | S3 ListObjectVersions |

- 失敗は、終了コードが0以外になり、理由を標準エラーに出す。
- 前の版に戻す手順は、運用の手順書(`docs/runbook.md`)に書く。手順書は実装の工程で作る。
