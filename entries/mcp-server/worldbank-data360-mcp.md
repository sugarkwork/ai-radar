---
name: "Data360 MCP Server"
genre: "mcp-server"
url: "https://github.com/worldbank/data360-mcp"
repo: "worldbank/data360-mcp"
license: "unknown"
stars: 48
language: "Python"
created: "2025-10-23"
updated: "2026-09-22"
forks: 10
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7830
archived: false
flags: ["unverified"]
risk_notes: "READMEはMIT LicenseとWorld Bank IGO Riderの適用を述べていますが、添付資料には各ライセンス本文がなく、条件の詳細は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:45:49.219078+00:00"
---

# Data360 MCP Server

## 出来ること

- READMEによると、World Bank Data360 Platformへのアクセスを提供するMCPサーバーです。指標検索、国別カバレッジ確認、メタデータ取得、国・期間・性別・年齢などの条件を使った時系列データ取得、指標ごとの利用可能なフィルター値の確認に対応すると説明されています。これらはREADMEの機能説明であり、実機での動作は確認していません。

## 目的・背景

- AIエージェントやチャットボットから、World Bankの開発データを構造化された形で利用するためのサーバーとして説明されています。READMEは、GDP、貧困、ジェンダー平等、気候などの指標を対象に挙げています。

## 依存関係

- READMEの前提条件はPython 3.11以上と、推奨のuvまたはpipです。LangChain／LangGraphクライアントやサンプルを含める場合は、追加のインストール手順として`uv sync --extra agent --group dev`が示されています。

## 実行条件

- README記載の手順は、リポジトリを取得して`uv sync`または`pip install -e .`を実行し、必要に応じて`.env.example`を`.env`へコピーして設定するものです。`uv run poe serve`で起動し、既定のMCP transportはHTTP、既定ポートは8000とされています。設定でtransportをSSEに、ポートを8021にする例もあります。実際の起動や接続は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのuvを使う例：`git clone https://github.com/worldbank/data360-mcp.git`、`cd data360-mcp`、`uv sync`、`cp .env.example .env`、`uv run poe serve`の順に実行します。エージェント連携の例では、まず`data360_search_indicators`で指標を検索し、続けて`data360_get_data`にデータベースID、指標ID、フィルターを渡してデータを取得します。

## 変更履歴

- 2026-12-22: 初回登録
