---
name: "Remotion Render Server Template"
genre: "video-gen"
url: "https://github.com/remotion-dev/template-render-server"
repo: "remotion-dev/template-render-server"
license: "unknown"
stars: 16
language: "TypeScript"
created: "2025-04-23"
updated: "2026-11-24"
forks: 11
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 5
size_kb: 16
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はAIエージェントが完全な動画制作スタジオになると述べるが、READMEが説明するのはレンダリングジョブを開始・追跡・キャンセルするExpress.jsサーバーテンプレートであり、そのスタジオ機能は記載されていない。 READMEには「一部の事業体には会社ライセンスが必要」とあるが、適用条件や料金はこの資料だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/RealMarvelX/status/2120876696286937499"]
fetched_at: "2026-12-07T14:29:53.053138+00:00"
---

# Remotion Render Server Template

## 出来ること

- Express.jsサーバーでレンダリングジョブを開始し、進捗を取得し、実行中のジョブをキャンセルできる。エンドポイントは `POST /renders`、`GET /renders/:id`、`DELETE /renders/:id`。

## 目的・背景

- Remotionの動画レンダリングジョブを扱うサーバーテンプレート。

## 依存関係

- READMEは依存パッケージの個別一覧を示していない。

## 実行条件

- READMEに記載された開発起動手順は `npm install` の後に `npm run dev`。本番起動は `npm start`。Docker利用時は `docker build -t remotion-render-server .` と `docker run -d -p 3000:3000 remotion-render-server`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install` を実行。 2. 開発時は `npm run dev`、本番時は `npm start` を実行。これらはREADME記載の手順で、独立した実行確認はしていない。

## 変更履歴

- 2026-12-07: 初回登録
