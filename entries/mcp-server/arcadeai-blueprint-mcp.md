---
name: "Blueprint MCP"
genre: "mcp-server"
url: "https://github.com/ArcadeAI/blueprint-mcp"
repo: "ArcadeAI/blueprint-mcp"
license: "unknown"
stars: 732
language: "Python"
created: "2025-11-22"
updated: "2026-07-22"
forks: 71
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14844
archived: false
flags: ["unverified"]
risk_notes: "READMEからライセンスは確認できない。利用にはArcadeへのサインアップとログイン、Google AI Studio APIキーの設定が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xclayo/status/2131847110299455746"]
fetched_at: "2026-12-27T09:28:33.978723+00:00"
---

# Blueprint MCP

## 出来ること

- Nano Banana Proを使い、コードベースやシステム設計を理解するための図を生成するMCPサーバー。READMEでは、コード構成図、APIシーケンス図、業務フローチャート、データフロー図のプロンプト例を掲載。`start_diagram_job`で生成を開始し、`check_job_status`で状態を確認、`download_diagram`でPNGをbase64形式で取得する手順が示されている。

## 目的・背景

- READMEは、コードやシステムアーキテクチャの理解を助ける図の生成を用途として説明している。HubSpot、Google Drive、GitHubなどのArcadeツールと組み合わせる例も掲載されている。

## 依存関係

- READMEのセットアップ手順ではPython仮想環境、`arcade-mcp`パッケージ、Arcadeアカウント、Google AI Studio APIキーを使用する。

## 実行条件

- READMEに記載された手順は、Arcadeへのログイン、`GOOGLE_API_KEY`のArcadeへの登録、サーバーのデプロイ、Arcade Gatewayの作成を経て、CursorのMCP設定にGateway URLを追加するもの。対応OS、必要なPythonバージョン、ライセンスはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python仮想環境を作成して有効化し、`pip install arcade-mcp`を実行。`arcade-mcp login`でログインし、Google AI Studio APIキーを取得して`arcade-mcp secret set GOOGLE_API_KEY="your_api_key_here"`で登録する。リポジトリをcloneして`arcade-mcp deploy`を実行し、ArcadeダッシュボードでGatewayを作成してデプロイ済みサーバーを追加する。最後にCursorのSettings → MCPでGateway URLを設定し、Cursorを再起動する。

## 変更履歴

- 2026-12-27: 初回登録
