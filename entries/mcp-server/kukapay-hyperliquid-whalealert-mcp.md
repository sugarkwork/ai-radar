---
name: "Hyperliquid WhaleAlert MCP"
genre: "mcp-server"
url: "https://github.com/kukapay/hyperliquid-whalealert-mcp"
flags: ["unverified"]
risk_notes: "READMEは「リアルタイム」と説明しているが、取得頻度や遅延は示されておらず独立確認もしていない。CoinGlass APIキーが必要。READMEにはstatus activeバッジがある一方、提供されたGitHub測定値では最終更新が2025-11-16で、直近30日・90日のコミットはいずれも0。"
repo: "kukapay/hyperliquid-whalealert-mcp"
stars: 14
forks: 12
open_issues: 0
size_kb: 18
language: "Python"
created: "2025-05-12"
updated: "2025-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139273741125276008"]
fetched_at: "2027-01-02T14:26:32.218374+00:00"
---

# Hyperliquid WhaleAlert MCP

## 出来ること

- READMEによると、`get_whale_alerts` はCoinGlass APIからHyperliquidの大口取引データを取得し、Markdown形式で返す。`summarize_whale_activity` プロンプトは取引活動の要約を促す。READMEは、名目価値100万ドル超のポジションを対象と説明している。売買注文を実行する機能はREADMEに記載されていない。

## 目的・背景

- 大口ポジションや取引活動をMCPクライアントから調べ、要約するためのサーバー。README記載の機能説明であり、データの正確性や監視効果は独立検証していない。

## 依存関係

- Python 3.10以上、uv、CoinGlass APIキーが必要とREADMEに記載。依存パッケージは`pyproject.toml`で管理され、`uv sync`で導入する手順が示されている。

## 実行条件

- READMEにはClaude Desktopへの登録例と、`COINGLASS_API_KEY`を環境変数に設定する構成例がある。MCP Inspectorからツールを実行する案内もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリ内で`uv sync`を実行する。CoinGlass APIキーを設定してから、README記載の`uv run mcp install mcp.py --name "Hyperliquid Whale Alert"`または手動設定例でMCPクライアントに登録する。

## 変更履歴

- 2027-01-02: 初回登録
