---
name: "Polymarket MCP Server"
genre: "mcp-server"
url: "https://github.com/caiovicentino/polymarket-mcp-server"
repo: "caiovicentino/polymarket-mcp-server"
license: "MIT"
stars: 786
language: "Python"
created: "2025-11-11"
updated: "2026-11-25"
forks: 157
open_issues: 14
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 1636
archived: false
flags: ["unverified"]
risk_notes: "AIによる分析・推奨、注文執行、安全機能などの効果はREADME上の作者の説明です。独立した実績検証や利益は確認していません。実売買にはPolygonウォレット認証が必要とREADMEにあります。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Co1n99/status/2132876085755097219"]
fetched_at: "2026-12-26T09:16:17.718399+00:00"
---

# Polymarket MCP Server

## 出来ること

- 公式READMEでは、Polymarket向けに市場検索・分析、注文、ポートフォリオ管理、WebSocketによる更新監視など45のツールを提供すると説明しています。注文の種類として指値・成行・一括注文、注文取消、ポジション管理を挙げています。これらはREADMEの機能説明で、実運用での性能や収益性を独立に確認したものではありません。

## 目的・背景

- 作者の説明では、ClaudeからPolymarketの市場を調査・分析し、ポジション管理や取引を行うためのMCPサーバーです。READMEにはDEMOモード（読み取り専用）と、Polygonウォレットを使う取引モードが記載されています。

## 依存関係

- README記載の導入方法はPython 3.10以上です。手動導入ではリポジトリを取得し、仮想環境を作成して `pip install -e .` を実行します。Claude Desktopとの接続例も掲載されています。

## 実行条件

- READMEではmacOS/Linux向けのシェルスクリプト、Windows向けの `install.bat`、手動導入を案内しています。DEMOモードはウォレット不要で読み取り専用、取引モードはPolygonウォレットの秘密鍵とアドレスを環境変数に設定する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDEMOモード手順は、リポジトリを取得して `./quickstart.sh` を実行する方法、または `.env.example` を `.env` にコピーして `DEMO_MODE=true` を設定する方法です。READMEは取引モードについて `POLYGON_PRIVATE_KEY` と `POLYGON_ADDRESS` の設定例も示しています。秘密鍵を扱う構成のため、実際の設定前にREADMEの安全設定と認証条件を確認してください。

## 変更履歴

- 2026-12-26: 初回登録
