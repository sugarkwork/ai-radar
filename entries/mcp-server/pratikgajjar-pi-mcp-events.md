---
name: "pi-mcp-events"
genre: "mcp-server"
url: "https://github.com/pratikgajjar/pi-mcp-events"
repo: "pratikgajjar/pi-mcp-events"
stars: 2
forks: 0
open_issues: 0
size_kb: 516
language: "TypeScript"
created: "2026-11-17"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 14
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123672739886100489"]
fetched_at: "2026-12-25T16:34:55.443307+00:00"
---

# pi-mcp-events

## 出来ること

- MCPサーバーが送るイベントを受けてPiセッションを起動する拡張。READMEによると、イベントデータはモデルに未信頼入力として渡され、ユーザー指示として扱わないよう明示される。イベント配信はexactly-onceではなく、クラッシュ時に重複再生される場合がある。

## 目的・背景

- READMEでは、Pi組み込みのMCPクライアントはツールやツール一覧の変更を扱う一方、イベントには対応しておらず、ユーザーが入力するまで新着メッセージやビルド失敗を検知できない点を背景としている。SEP-3415対応のイベントを使ってセッションを起動する。

## 依存関係

- Node 22.19以降が必要。Pi自身のmcp.jsonに登録されたMCPサーバーを利用する。イベントを送る側のMCPサーバーもSEP-3415を実装している必要があり、未対応サーバーにイベント機能を追加するものではない。

## 実行条件

- README記載の制約として、webhookは非対応。イベントはページ単位で受信し、ディスク容量の上限に達すると受信を一時停止する。保留中のイベントは削除しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:@pratikgajjar/pi-mcp-events` で導入し、Piで「Subscribe to message.received on letagents.」のように購読を指示する。購読を直接設定する場合は `~/.pi/agent/mcp-events.json` にsubscriptionsを記載する。`/mcp-events` で購読と状態を確認する。

## 変更履歴

- 2026-12-25: 初回登録
