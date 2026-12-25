---
name: "LibreTV"
genre: "other"
url: "https://github.com/LibreSpark/LibreTV"
repo: "LibreSpark/LibreTV"
license: "AGPL-3.0"
stars: 28251
language: "TypeScript"
created: "2025-04-06"
updated: "2026-12-25"
forks: 32600
open_issues: 26
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 4575
archived: false
flags: ["unverified"]
risk_notes: "投稿にある4K再生、広告なし、紹介された作品の視聴可否はREADMEから確認できません。READMEでは利用者が第三者の再生ソースを追加する方式で、コンテンツの合法性は各ソースに委ねると説明されています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136406095510073767"]
fetched_at: "2026-12-25T19:47:02.381384+00:00"
---

# LibreTV

## 出来ること

- 複数の動画ソースを検索して結果をまとめ、選んだソースを再生するWebアプリです。READMEにはHLS再生、視聴履歴と再生位置の保存、ライブ/IPTVのM3U購読・チャンネル検索・再生、XMLTV番組表への対応が記載されています。

## 目的・背景

- Next.js移行版として、動画の集約検索と視聴を提供するプロジェクトです。READMEでは、動画ソースは利用者が追加し、プロジェクト自体はコンテンツを内蔵・保存・制作しないと説明しています。

## 依存関係

- README記載の構成はNext.js 15（App Router）、TypeScript、Tailwind CSS、ArtPlayer、hls.jsです。Dockerを使わない手動実行ではnpmを利用します。

## 実行条件

- Docker Composeでの起動、またはNode.js 18以上を使うstandalone配布物の起動手順がREADMEにあります。standalone実行例ではPASSWORDとPORTを指定します。手動実行はnpm install、ビルド後にnpm startです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う場合は、READMEに従って.envにPASSWORDを設定し、docker compose pull && docker compose up -d を実行します。手動実行では npm install、PASSWORDを設定して npm run build、その後 PASSWORDを設定して npm start を実行します。利用時は設定画面でApple CMS形式の動画ソースを追加します。

## 変更履歴

- 2026-12-25: 初回登録
