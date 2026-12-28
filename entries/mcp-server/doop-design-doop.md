---
name: "Doop"
genre: "mcp-server"
url: "https://github.com/doop-design/doop"
repo: "doop-design/doop"
license: "AGPL-3.0"
stars: 2992
language: "TypeScript"
created: "2026-08-22"
updated: "2026-12-28"
forks: 382
open_issues: 210
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26775
archived: false
flags: ["unverified"]
risk_notes: "README identifies Doop as open source and provides self-hosting instructions, but does not establish that the hosted doop.design service is free or specify its pricing."
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:17:47.230501+00:00"
---

# Doop

## 出来ること

- ブラウザー上の共有キャンバスで、人とAIエージェントが同じデザインを編集できます。キャンバス内のフレームはサンドボックス化されたiframeでHTMLを表示します。READMEでは、MCPクライアント経由の編集、ライブカーソルや共同編集、ページ管理、クリック可能なプロトタイプ、図形・テキスト・レイアウト編集を案内しています。

## 目的・背景

- READMEではPaper.designのオープンソース代替として紹介されています。Claude Code、Codex、ChatGPT、CursorなどのMCPクライアントと、内蔵Doop Agentの利用を説明しています。

## 依存関係

- 開発・ビルドにはBunを使用し、サーバーはNodeで実行します。`bun run dev`と`bun run build`ではNodeもPATH上に必要です。既定では埋め込みPostgres（PGlite）を使い、README記載の基本起動に外部サービス設定は不要です。

## 実行条件

- READMEの最短起動手順は、リポジトリをcloneし、`bun install`、`bun run dev`を実行する方法です。本番ビルドはDocker Compose、または`bun run build && bun run start`で起動できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/kgoedecke/doop && cd doop
bun install
bun run dev
```
MCPクライアントの接続はREADMEの「Connect an AI agent」等の案内に従います。

## 変更履歴

- 2026-12-28: 初回登録
