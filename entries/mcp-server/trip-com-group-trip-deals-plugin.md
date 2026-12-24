---
name: "trip-deals"
genre: "mcp-server"
url: "https://github.com/Trip-com-Group/trip-deals-plugin"
repo: "Trip-com-Group/trip-deals-plugin"
license: "Apache-2.0"
stars: 552
language: "unknown"
created: "2026-12-07"
updated: "2026-12-23"
forks: 23
open_issues: 4
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 103
archived: false
flags: ["unverified"]
risk_notes: "READMEは検索機能が一時停止中で、記載のインストール・利用手順は参考用と明記している。検索サービスの再開時期は不明。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2135977495145197916"]
fetched_at: "2026-12-24T15:28:46.148303+00:00"
---

# trip-deals

## 出来ること

- Trip.comのリモートMCPサーバーを通じて、ホテル、航空券、列車、レンタカーを検索する。README記載の接続先は https://ext-agent-api.trip.com/mcp。OpenClaw、Hermes Agent、Gemini CLI、Antigravity、Muse、Claude、Grok、およびStreamable HTTP対応のMCPクライアント向け設定例がある。READMEでは、検索結果からTrip.comへ移動して予約する手順を案内している。

## 目的・背景

- AIエージェントからTrip.comの旅行検索を利用できるようにする公式プロジェクト。READMEはAPIキー、アカウント、ローカルサーバーが不要と説明している。

## 依存関係

- リモートMCPサーバーを利用する。任意のMCPクライアントで接続する場合、READMEはStreamable HTTP対応を条件としている。各クライアント固有の追加条件はREADMEの該当する設定手順を参照。

## 実行条件

- 接続先は https://ext-agent-api.trip.com/mcp。READMEにはOpenClaw 2026.12以降、Hermes Agent 0.23以降の記載があり、Gemini CLIは0.56でテストしたと記載されている。Claude、Grokなどはカスタムコネクターとして接続する手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Streamable HTTP対応クライアントに `https://ext-agent-api.trip.com/mcp` を登録する。READMEの汎用JSON例では、`mcpServers` 内の `trip` に `type: "http"` と `url` を指定する。OpenClawなどはREADMEのクライアント別インストール手順を利用する。README記載時点では検索機能が一時停止中で、手順は参考用。

## 変更履歴

- 2026-12-24: 初回登録
