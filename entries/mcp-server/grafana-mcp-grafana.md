---
name: "Grafana MCP server"
genre: "mcp-server"
url: "https://github.com/grafana/mcp-grafana"
repo: "grafana/mcp-grafana"
stars: 3822
forks: 554
open_issues: 155
size_kb: 25061
language: "Go"
created: "2024-12-24"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/Astrodevil_/status/2125552647034094077"]
fetched_at: "2026-12-28T22:15:46.181048+00:00"
---

# Grafana MCP server

## 出来ること

- Grafanaのダッシュボード検索・取得・作成・更新、データソース情報の参照、PrometheusやLokiのクエリなどをMCP経由で扱う。ノートブック、パネルクエリ、InfluxDB、SQL関連の一部ツールは既定で無効で、設定により有効化する。

## 目的・背景

- Grafanaインスタンスとその周辺機能へ、MCPクライアントからアクセスするためのサーバー。大きなダッシュボードの取得はコンテキストを多く消費する場合があり、READMEでは概要取得やJSONPathによる部分取得を案内している。

## 依存関係

- クイックスタートではuvが必要。Grafana 9.0以降が全機能の要件で、特にデータソース関連の操作はそれ以前の版で利用できないAPIがある場合がある。

## 実行条件

- MCPクライアントの設定にサーバーコマンド、GrafanaインスタンスのURL、サービスアカウントトークンを設定する。READMEにはDocker、バイナリ、Helmによる導入方法もあると記載。機能によって追加のGrafana権限スコープやfeature toggle、画像レンダラーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従いuvを用意し、MCPクライアント設定へ `uvx` と `mcp-grafana` を登録する。`GRAFANA_URL` と `GRAFANA_SERVICE_ACCOUNT_TOKEN` を設定して接続する。Grafana Cloudの場合はインスタンスURLを指定する。

## 変更履歴

- 2026-12-28: 初回登録
