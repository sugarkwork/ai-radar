---
name: "GameAnalytics MCP Server"
genre: "mcp-server"
url: "https://github.com/GameAnalytics/GA-MCP"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEの環境変数名はインストール節と実装ガイドで表記が異なる。APIキーの設定時は注意が必要。"
repo: "GameAnalytics/GA-MCP"
stars: 0
forks: 0
open_issues: 0
size_kb: 91
language: "Python"
created: "2025-12-08"
updated: "2026-01-12"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2135609851850195149"]
fetched_at: "2026-12-23T22:10:52.042615+00:00"
---

# GameAnalytics MCP Server

## 出来ること

- GameAnalytics Metrics APIをMCP経由でAIアシスタントに接続する。ゲーム・スタジオ・指標の探索、DAU/WAU/MAU、D1/D7/D30継続率、売上、課金転換率、セッション時間、広告指標などの取得をREADMEが説明している。読み取り専用として設計され、取得データはLLMのコンテキストに渡される。

## 目的・背景

- ゲーム運営データを自然言語で分析するための接続手段。例えばiOSとAndroidの継続率を比較する用途が示されている。

## 依存関係

- Python 3.11以上、GameAnalytics Metrics APIの有効なAPIキーが必要。

## 実行条件

- READMEではローカル実行を説明し、Claude DesktopとCursorの設定例を掲載している。取得データをLLMに渡す際は組織のデータ管理方針を確認する。OSの明示的な対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GameAnalyticsのPipelineIQ → Metrics API → Generate Keyでキーを生成する。
2. `pip install git+https://github.com/GameAnalytics/GA-MCP` を実行する。
3. Claude Desktopの設定でcommandを`python3`、argsを`["-m", "ga_mcp.server"]`、envの`GAMEANALYTICS_API_KEY`を取得したキーに設定する。CursorではMCP Serversに同コマンドと環境変数を登録する。
4. 接続後、対象ゲームの先週のDAUと売上などを質問する。

## 変更履歴

- 2026-12-23: 初回登録
