---
name: "mcp-memory-service"
genre: "mcp-server"
url: "https://github.com/doobidoo/mcp-memory-service"
repo: "doobidoo/mcp-memory-service"
license: "Apache-2.0"
stars: 2219
language: "Python"
created: "2024-12-26"
updated: "2026-12-22"
forks: 460
open_issues: 29
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 89901
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:30:48.092891+00:00"
---

# mcp-memory-service

## 出来ること

- READMEでは、AIエージェント向けのセルフホスト型共有メモリとして、REST API、MCP、OAuth、CLI、ダッシュボードを提供すると説明しています。機能として、エージェント間の知識グラフ共有、エージェントIDによる記憶のタグ付け、会話単位の重複排除制御、SSE通知、ONNXによるローカル埋め込みを挙げています。READMEの「5ms」検索などの性能表現は作者側の説明で、独立した実測結果ではありません。

## 目的・背景

- READMEは、AIアシスタントが新しいチャットで過去の文脈を失う問題に対し、プロジェクトの文脈や設計判断を保存し、エージェントや実行をまたいで取得する用途を説明しています。

## 依存関係

- READMEの基本インストール例は `pip install "mcp-memory-service[sqlite]"` です。READMEによれば `[sqlite]` extra はローカルONNX埋め込みモデルを含み、これを付けない場合のセマンティック検索はハッシュ埋め込みにフォールバックします。

## 実行条件

- READMEには、Claude Desktop向けの設定例として `memory server` を起動するMCP設定があり、Windows、macOS、Linuxの設定ファイル位置が記載されています。REST APIを使う例では `MCP_ALLOW_ANONYMOUS_ACCESS=true memory server --http` としています。各環境での動作は独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1. `pip install "mcp-memory-service[sqlite]"` を実行。2. Claude Desktopの設定ファイルに `mcpServers` の `memory` エントリを追加し、`command` を `memory`、`args` を `["server"]` に設定。3. Claude Desktopを再起動する。uvを使う場合は `uv tool install "mcp-memory-service[sqlite]"`、またはREADME記載の `uvx` 起動設定も選べます。

## 変更履歴

- 2026-12-22: 初回登録
