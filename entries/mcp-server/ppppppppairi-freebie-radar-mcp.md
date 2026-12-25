---
name: "freebie-radar-mcp"
genre: "mcp-server"
url: "https://github.com/ppppppppairi/freebie-radar-mcp"
flags: ["unverified"]
risk_notes: "Resource Radarの非公式クライアント。READMEによると公開APIにはバージョン維持の保証がなく、応答形式の変更で動作しなくなる可能性がある。福利情報の有効性や品質は独立確認していない。"
repo: "ppppppppairi/freebie-radar-mcp"
stars: 0
forks: 0
open_issues: 0
size_kb: 7
language: "unknown"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:27:57.111347+00:00"
---

# freebie-radar-mcp

## 出来ること

- `list_deals`で最近の福利情報を日数・カテゴリ・種類・最低スコアなどで絞り込める。`search_deals`で全体をキーワード検索でき、`preset="verified"`や`min_score`も指定できる。`list_categories`、`list_sources`、`daily_digest`で分類、収集元、編集者による日次選集を取得する。

## 目的・背景

- AIクレジット、ゲーム、ソフトウェア、VPSなどの公開福利情報をAIアシスタントから参照するためのstdio MCPサーバー。READMEではアカウントやAPIキーを使わず、公開JSON APIを読み取ると説明している。

## 依存関係

- READMEではPython 3.12以上、mcp==1.30.0、httpx==0.29.0を指定。FastMCPの名称変更によりmcpは2未満を維持するよう記載されている。

## 実行条件

- ローカルのstdio MCPサーバーとして起動する。READMEの仮想環境例はUnix系のパスを使用。必要に応じてRADAR_BASE_URL、HTTPS_PROXY、HTTP_PROXY、RADAR_CA_BUNDLE、SSL_CERT_FILEを設定する。公開APIへのネットワーク接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、`python3 -m venv .venv`で仮想環境を作り、`.venv/bin/pip install -r requirements.txt`で依存関係を導入し、`.venv/bin/python server.py`で起動する。MCPクライアントの設定に仮想環境のPythonとserver.pyの絶対パスを登録する。READMEには`.venv/bin/python test_client.py`によるスモークテストも記載されている。

## 変更履歴

- 2026-12-25: 初回登録
