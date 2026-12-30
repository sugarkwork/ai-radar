---
name: "AnakinScraper OSS"
genre: "rag"
url: "https://github.com/Anakin-Inc/anakin"
flags: ["unverified"]
risk_notes: "添付READMEのclone先は確認済みの対象URLとは異なる https://github.com/Anakin-Inc/anakinscraper-oss.git であり、両URLの関係は未確認。対応自然言語と日本語対応は不明。"
repo: "Anakin-Inc/anakin"
stars: 3727
forks: 133
open_issues: 83
size_kb: 300
language: "Go"
created: "2026-03-17"
updated: "2026-08-18"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ruyi3699/status/2125796183977185383"]
fetched_at: "2026-12-30T00:22:43.499807+00:00"
---

# AnakinScraper OSS

## 出来ること

- READMEによると、Webページを取得してMarkdownに変換し、Geminiを使って構造化JSONを抽出できる。同期・非同期・最大10 URLのバッチ処理に対応し、Web管理画面も備える。Geminiによる抽出には利用者自身のAPIキーが必要。

## 目的・背景

- RAGやAIエージェント向けのWebデータ取得を想定した、セルフホスト型スクレイピングAPI。READMEはHTTP、ブラウザ、外部APIの順にフォールバックする方式を説明している。

## 依存関係

- 基本構成はGo 1.25以上。永続化にはPostgreSQLを利用でき、JavaScriptを多用するサイトには別途ブラウザサービスを追加できる。フル構成にはDockerとDocker Composeが必要。

## 実行条件

- Goのみの構成ではジョブをメモリに保存し、再起動時に失う。Dockerのフル構成ではサーバー、Camoufoxブラウザサービス、PostgreSQLを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリの取得先を確認した上で、READMEのGo向け手順では `cd server` に続けて `go run cmd/server/main.go` を実行する。同期取得は `POST /v1/scrape` に対象URLを含むJSONを送る。READMEのclone先は対象URLと異なり、両者の関係は未確認。

## 変更履歴

- 2026-12-30: 初回登録
