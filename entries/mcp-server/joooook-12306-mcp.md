---
name: "12306-mcp"
genre: "mcp-server"
url: "https://github.com/Joooook/12306-mcp"
repo: "Joooook/12306-mcp"
license: "MIT"
language: "TypeScript"
created: "2025-04-14"
updated: "2026-12-25"
forks: 357
open_issues: 6
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 679
archived: false
flags: ["unverified"]
risk_notes: "READMEは「学習用」としています。検索結果の正確性や実際の利用可能性は独立検証していません。投稿にある、AIに旅行計画・抢票・ホテル予約まで任せられるという見通しはREADMEで確認できず、登録内容には含めていません。"
stars: 2581
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2131575515249361394"]
fetched_at: "2026-12-27T12:50:27.859898+00:00"
---

# 12306-mcp

## 出来ること

- 12306の乗車券情報検索、列車情報のフィルター、過站検索、中継検索を提供するとREADMEに記載されています。中継検索には中継駅の指定や検索ページ数の上限があり、出発時刻や返却件数などの条件も設定できます。

## 目的・背景

- Model Context Protocol（MCP）に基づく12306チケット検索サーバーとして説明されています。READMEは学習用プロジェクトとしています。

## 依存関係

- Node.js 20以降が必要です。インストール例はGit clone後に `npm i` を実行する手順です。

## 実行条件

- CLIはstdioで `npx -y 12306-mcp`、HTTPでは `--port` を指定して起動できます。HTTPサービスの既定ポートは8080で、既定ではlocalhost、127.0.0.1、[::1]からのHostとOriginを許可します。Dockerでのstdio・HTTP起動例もREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以降の環境で `npx -y 12306-mcp` を実行するとstdioモードで起動します。HTTPで使う場合は `npx -y 12306-mcp --port 8080` のように起動します。MCPクライアントの設定例はREADMEに掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
