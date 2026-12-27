---
name: "Docling MCP"
genre: "mcp-server"
url: "https://github.com/docling-project/docling-mcp"
repo: "docling-project/docling-mcp"
license: "MIT"
stars: 825
language: "Python"
created: "2025-03-14"
updated: "2026-12-08"
forks: 156
open_issues: 28
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 16
size_kb: 13892
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2137213415164940543"]
fetched_at: "2026-12-27T20:01:10.868290+00:00"
---

# Docling MCP

## 出来ること

- Doclingライブラリを使い、PDFを構造化形式のDoclingDocument JSONに変換するMCPツールを提供する。READMEには文書生成、ローカルキャッシュ、ローカルファイルとURLを入力元にする機能、メモリ管理、Milvusへのアップロードと検索を使うRAG機能も記載されている。OCRと表構造検出は変換パイプラインの設定項目として案内されている。

## 目的・背景

- Doclingの文書変換・処理機能をMCP経由でクライアントアプリケーションから呼び出せるようにするサービス。READMEはキャッシュによる性能改善も説明しているが、変換品質や性能の独立した評価値は示していない。

## 依存関係

- READMEの互換表ではdocling-mcp 3.0.0以降はMCP Python SDK 2.0.0以降、2.0.0以上3.0.0未満はSDK 1.9.4以上2.0.0未満に対応する。Remote modeではDocling Serve APIへのアクセスが必要。Local modeでは `docling-mcp[local]` をインストールする。

## 実行条件

- README記載の導入方法は `pip install docling-mcp`（remote mode）または `pip install docling-mcp[local]`（local mode）。Remote modeでは `DOCLING_MCP_SERVICE_URL` と必要に応じて `DOCLING_MCP_SERVICE_API_KEY` を設定し、`DOCLING_MCP_CONVERSION_MODE=remote` を指定する。Local modeでは `DOCLING_MCP_CONVERSION_MODE=local` を指定する。Hybrid modeはlocal extrasを導入し、remote設定と `DOCLING_MCP_FALLBACK_TO_LOCAL=true` を組み合わせる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 利用形態に応じて `pip install docling-mcp` または `pip install docling-mcp[local]` を実行する。2. Remote modeならDocling ServeのURL、必要な場合はAPIキー、変換モードを環境変数に設定する。Local modeなら変換モードを `local` に設定する。3. MCPクライアント設定からサーバーを起動・接続する。具体的なクライアント設定例はREADMEに掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
