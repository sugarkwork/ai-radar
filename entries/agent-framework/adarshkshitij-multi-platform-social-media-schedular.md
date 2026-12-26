---
name: "Social0"
genre: "agent-framework"
url: "https://github.com/adarshkshitij/Multi-Platform-Social-Media-Schedular"
repo: "adarshkshitij/Multi-Platform-Social-Media-Schedular"
license: "AGPL-3.0"
stars: 1
language: "unknown"
created: "2026-09-17"
updated: "2026-09-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 145063
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象リポジトリURLは adarshkshitij/Multi-Platform-Social-Media-Schedular だが、READMEのQuickstartが案内するclone先は Abhishek-B-R/social0-oss.git。READMEが対象リポジトリのものか確認できない。 添付READMEのQuickstartに記載されたclone先は https://github.com/Abhishek-B-R/social0-oss.git で、対象URL https://github.com/adarshkshitij/Multi-Platform-Social-Media-Schedular と一致しません。READMEの対象リポジトリへの帰属と、記載機能の実用・再現性は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:44:17.357913+00:00"
---

# Social0

## 出来ること

- READMEには、9つのSNSへの並列投稿、投稿予約・カレンダー、投稿分析、コメントとDMの統合受信箱、チーム権限管理が記載されています。ダッシュボードと同じ操作をREST API、CLI、MCPサーバーから利用でき、AIエージェント向けの投稿作成・予約・分析・返信機能も説明されています。これらはREADMEの説明であり、対象リポジトリ上での動作は未確認です。

## 目的・背景

- READMEは、複数SNSごとに異なる認証・投稿APIや、並行投稿の完了処理、分析・受信箱のライブ読み込みなどを実装上の課題として挙げています。

## 依存関係

- READMEのQuickstartにはNode.js 20以上、Postgres、Redis、Cloudflare R2が必要とあります。利用するSNSに応じて各プラットフォームのOAuthアプリも必要です。

## 実行条件

- READMEはNode.js 20以上を要求し、開発起動例として `npm run install:all` と `npm run dev` を掲載しています。Quickstart記載のclone先は対象URLと異なるため、この手順が対象リポジトリで再現できるかは未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、`backend/.env.example` と `frontend/.env.example` から環境ファイルを作成し、`npm run install:all`、続けて `npm run dev` を実行する流れです。READMEのclone先は対象URLと一致しません。

## 変更履歴

- 2026-12-26: 初回登録
