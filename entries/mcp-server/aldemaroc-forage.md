---
name: "Forage"
genre: "mcp-server"
url: "https://github.com/aldemaroc/forage"
repo: "aldemaroc/forage"
license: "AGPL-3.0"
stars: 97
language: "Python"
created: "2026-08-06"
updated: "2026-12-23"
forks: 9
open_issues: 3
commits_30d: 40
commit_cadence: "daily"
commits_90d: 61
size_kb: 450
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138122932907843841"]
fetched_at: "2026-12-31T12:32:30.106397+00:00"
---

# Forage

## 出来ること

- ForageはAIエージェントやアプリ向けのセルフホスト型HTTPサービスです。内蔵検索エンジンまたは既存のSearXNGを使った検索と、WebページやPDF、DOCX、XLSX、PPTX、RTFからのMarkdown抽出を提供します。REST、MCP over HTTP/stdio、Hermesプラグイン、Firecrawl・SearXNG互換APIに対応するとREADMEに記載されています。検索はGoogle、Bing、DuckDuckGo、Yahoo、Braveの各エンジンを選べ、検索APIキーは不要との説明です。

## 目的・背景

- 検索とページ抽出を1つのセルフホストHTTPサービスにまとめ、キュー、データベース、ブローカーを別途運用せずにローカルまたはプライベート環境で使う構成です。READMEは小さく扱いやすい運用を目的として説明しています。

## 依存関係

- Docker Engine 24以降とCompose v2が必要です。イメージにはChromiumが含まれ、空きディスク容量の目安は約3 GBとREADMEにあります。検索は既定のForageプロバイダーで追加サービスなしに利用でき、既存のSearXNGを検索元として使う構成も選べます。

## 実行条件

- README記載の基本手順は、公式リポジトリをcloneし、`config.example.yaml`を`config.yaml`へ、`.env.example`を`.env`へコピーしてから、`docker compose pull`と`docker compose up -d`を実行する流れです。`config.yaml`を変更した場合はコンテナ再起動が必要で、ホットリロードはありません。Hermes連携はプラグインのコピー、有効化、サービスURLの設定、検索・抽出バックエンドの設定、Gateway再起動をREADMEが案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneして`config.yaml`と`.env`を用意し、`docker compose pull`、`docker compose up -d`を実行します。起動後はREADME記載のhealthエンドポイントへのcurlで状態を確認できます。Hermesで使う場合は、READMEの手順に沿って同梱プラグインを`~/.hermes/plugins/web/forage`へコピーし、`hermes plugins enable web/forage`を実行して接続先と検索・抽出バックエンドを設定します。

## 変更履歴

- 2026-12-31: 初回登録
