---
name: "Crossposter"
genre: "other"
url: "https://github.com/apoorvdarshan/crossposter"
repo: "apoorvdarshan/crossposter"
license: "MIT"
stars: 40
language: "TypeScript"
created: "2026-05-29"
updated: "2026-08-25"
forks: 12
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7151
archived: true
flags: ["unverified"]
risk_notes: "X、Instagram、YouTube、Pinterestなどの連携には非公式方式が含まれる。READMEは、各プラットフォームの変更で動作しなくなる可能性や、ログイン確認・制限・アカウント制限の可能性を記載している。投稿予約は予定時刻にサーバーが稼働している必要がある。実機での動作は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:16.094400+00:00"
---

# Crossposter

## 出来ること

- READMEによると、自分が管理するSNSアカウント向けのローカル／セルフホスト型投稿ダッシュボード。複数チャンネルへの投稿、画像・動画などの添付、即時投稿、予約投稿、予約一覧の編集・破棄、ローカルの投稿履歴に対応すると説明されている。対応チャンネルとしてX、LinkedIn、Bluesky、Mastodon、Instagram、YouTube、Dev.to、Pinterest、Hacker News、Nostr、Dribbbleを掲載。連携方式はチャンネルごとに異なり、一部は非公式方式。

## 目的・背景

- READMEでは、個人利用を想定した小規模な投稿ダッシュボードとして説明されている。データベース、キューサービス、複数ユーザー向けの製品レイヤーを設けず、ローカルまたは小規模なサーバーで動かす設計としている。

## 依存関係

- READMEの開発手順は`npm install`と`npm run dev:local`。npxまたはnpmでの起動方法も記載されている。Nodeの必要バージョンや依存パッケージ一覧は、提供されたREADME本文では確認できない。

## 実行条件

- READMEはMac、VPS、Render、Nodeホストでの実行例を挙げている。予約投稿は指定時刻にCrossposterサーバーが稼働している必要があり、停止中に時刻を過ぎた場合は、サーバー再起動後にスケジューラーが動いた時点で投稿すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpx起動手順は`npx @apoorvdarshan/crossposter@latest`。開発用途ではリポジトリを取得した後、`npm install`、`npm run dev:local`を実行する。実際の起動・投稿は未確認。

## 変更履歴

- 2026-12-26: 初回登録
