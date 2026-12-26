---
name: "HeartBeat 2.0"
genre: "agent-framework"
url: "https://github.com/electricsheephq/heartbeat2"
repo: "electricsheephq/heartbeat2"
license: "Apache-2.0"
stars: 428
language: "Python"
created: "2026-10-11"
updated: "2026-12-26"
forks: 18
open_issues: 125
commits_30d: 96
commit_cadence: "daily"
commits_90d: 100
size_kb: 8953
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2132416579803525518"]
fetched_at: "2026-12-26T17:46:52.153916+00:00"
---

# HeartBeat 2.0

## 出来ること

- Hermesエージェントに定期的な起動、フォローアップ、ファイル・プロセス・URL・読み取り専用コマンド・Hermesイベントの監視、継続的な役割を設定できる。READMEによると、監視条件が満たされるまでwatcherはモデル呼び出しを行わず、起動は所属する会話とそのモデルで実行される。

## 目的・背景

- メッセージ間もエージェントに役割や監視対象を持たせ、設定したターン数・メッセージ数などの上限内で作業を続けられるようにするHermesプラグイン。

## 依存関係

- Hermes ≥ 0.21.6とメッセージングゲートウェイが必要。macOSまたはLinuxのDesktop・TUIセッションではHermes 0.23以降が必要。Python ≥ 3.11。READMEには追加のインストール物は不要とある。

## 実行条件

- README記載の対応環境は、Telegram、Discord、Slack、WhatsAppなどのHermesゲートウェイ、またはHermes 0.23以降のmacOS/Linux Desktop・TUI。ゲートウェイ経由でターンを開始するにはHermes設定 `plugins.entries.heartbeat2.allow_gateway_injection` を有効にしてゲートウェイを再起動する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `hermes plugins install electricsheephq/heartbeat2 --enable` で導入。ゲートウェイ利用時は `hermes config set plugins.entries.heartbeat2.allow_gateway_injection true` を設定して `hermes gateway restart` を実行し、新しい会話で `/pulse` を確認する。READMEの例では「Remind me in 1 minute to stretch」と依頼して一度限りのリマインダーを設定し、`/pulse list` や `/pulse why <id>` で状況を確認する。

## 変更履歴

- 2026-12-26: 初回登録
