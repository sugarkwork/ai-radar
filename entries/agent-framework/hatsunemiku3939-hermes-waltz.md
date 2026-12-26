---
name: "Hermes Waltz"
genre: "agent-framework"
url: "https://github.com/HatsuneMiku3939/hermes-waltz"
repo: "HatsuneMiku3939/hermes-waltz"
license: "MIT"
stars: 27
language: "Python"
created: "2026-12-14"
updated: "2026-12-26"
forks: 2
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2100
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2133049553909629281"]
fetched_at: "2026-12-26T07:03:19.819157+00:00"
---

# Hermes Waltz

## 出来ること

- Hermes Waltzは、Hermes Agent上で動く常駐型アシスタントプラグインです。接続した受信箱ソースを定期確認し、変化がない場合は通知せず、変化がある場合は静観、事前許可された処理、後で通知するタイマー、または既存のDiscord・Telegram・Hermes Webapp・CLIへの通知に振り分けます。任意の日次ブリーフ機能もあります。READMEの説明に基づく機能紹介で、独立した動作検証は行っていません。

## 目的・背景

- 変更のない定期確認ではLLM呼び出しとメッセージ送信を行わず、変更や期限到来時にHermesの判断機能へ処理を渡す設計です。差分確認、重複排除、状態保持にはSQLiteを使うとREADMEに記載されています。

## 依存関係

- Hermes Agent 0.22.6以上とPython 3.11以上が要件です。少なくとも1つのHermesチャンネル（Discord、Telegram、Webapp、CLI）が必要です。GmailやGoogle Calendarなどのホスト型コネクター、またはMCPサーバーは任意です。

## 実行条件

- READMEは、バックグラウンドでホスト型コネクターをポーリングするにはHermes設定のplugins.isolationをin_processにする必要があると説明しています。プラグインを有効にし、ゲートウェイを再起動してからルートを接続する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、リポジトリを~/.hermes/plugins/hermes-waltzへcloneし、Webapp用plugin.jsを~/.hermes/desktop-plugins/hermes-waltz/plugin.jsへコピーします。続いてhermes plugins enable hermes-waltzとhermes config set plugins.entries.hermes-waltz.allow_gateway_injection trueを実行し、plugins.isolation: in_processを設定してhermes plugins doctor hermes-waltz、hermes gateway restartを実行します。その後、利用するチャンネルでWaltzルートとソース、ポーリング間隔を指定してバインドします。

## 変更履歴

- 2026-12-26: 初回登録
