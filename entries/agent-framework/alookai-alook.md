---
name: "Alook"
genre: "agent-framework"
url: "https://github.com/alookai/alook"
flags: ["unverified"]
risk_notes: "投稿が紹介するAnthropicの5要素アーキテクチャとAlookの機能対応は未確認。READMEに記載のない機能をAlookの機能として扱わない。"
repo: "alookai/alook"
stars: 1690
forks: 243
open_issues: 91
size_kb: 219635
language: "TypeScript"
created: "2026-04-03"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2122757182491902201"]
fetched_at: "2026-12-23T04:42:47.117708+00:00"
---

# Alook

## 出来ること

- 人とAIエージェントが同じルームで会話・作業できるようにし、ローカルのコーディングエージェントを接続する。READMEでは、エージェントに固有のID、ハンドル、受信箱、ルーム参加を持たせると説明している。対応ランタイムとしてClaude Code、Codex、Cursor、OpenCode、Pi、Grok、Antigravityを掲載している。

## 目的・背景

- 既存のローカルエージェントを共有ルームから利用し、チームや友人と一緒に作業するための製品。READMEはローカルファーストで、エージェントが利用者のマシン上で動作すると説明している。

## 依存関係

- READMEの開発構成図には、クライアント側の@alook/daemon、ホスト側の@alook/app、WebSocket、SQLite、ファイルストレージが記載されている。公開Appまたはdaemonパッケージの実行前にNode.js 22.12以上が必要。

## 実行条件

- README記載のクイックスタートでは、Node.js 22.12以上を用意し、`npx @alook/app onboard`を実行する。セットアップでマシン接続とランタイム検出を行い、Alookをローカルで起動するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.12以上をインストールする。2. `npx @alook/app onboard`を実行する。3. 案内に従ってマシンを接続し、ランタイムを検出してAlookを起動する。

## 変更履歴

- 2026-12-23: 初回登録
