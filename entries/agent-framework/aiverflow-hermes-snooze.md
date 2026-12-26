---
name: "hermes-snooze"
genre: "agent-framework"
url: "https://github.com/AIverflow/hermes-snooze"
repo: "AIverflow/hermes-snooze"
license: "unknown"
stars: 5
language: "Python"
created: "2026-11-07"
updated: "2026-12-11"
forks: 1
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 52
size_kb: 465
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、利用条件は不明。TelegramとDiscord以外のHermes対応プラットフォームは未テストと記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123989819248328912"]
fetched_at: "2026-12-26T09:12:04.710862+00:00"
---

# hermes-snooze

## 出来ること

- Hermes Agent上で、指定時刻や間隔で繰り返すリマインダーを作成できます。利用者が確認語を返すか設定した上限に達すると停止します。`later`による延期、選択肢への返信、確認後にエージェントへ渡す`then`アクションにも対応するとREADMEに記載されています。

## 目的・背景

- READMEでは、定期実行するHermes cronと、利用者の返答を待つSnoozeを用途で区別しています。Snoozeは返答が必要なリマインダー向けとして説明されています。

## 依存関係

- Hermes Agent 0.22.7以上、2.0.0未満とPython 3.11以上が必要です。通知先としてHermesのメッセージングプラットフォームを少なくとも1つ設定する必要があります。

## 実行条件

- Hermes gatewayが起動し、マシンが稼働中である必要があります。TelegramのプライベートチャットとDiscordはテスト済みとREADMEに記載されています。他のHermes対応プラットフォームは未テストです。音声メモによる確認とWhatsApp Cloud APIには対応せず、リアクション確認はTelegramプライベートチャットのみです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `hermes plugins install AIverflow/hermes-snooze`、`hermes plugins enable snooze`、`hermes gateway restart`を実行します。Hermesに接続済みのTelegramプライベートチャットまたはDiscordで`/snooze test`を送り、テスト通知に`Ok`と返信します。例として`/snooze Drink a glass of water in 1m every 1m`でリマインダーを作成できます。

## 変更履歴

- 2026-12-26: 初回登録
