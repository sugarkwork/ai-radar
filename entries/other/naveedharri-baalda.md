---
name: "Baalda"
genre: "other"
url: "https://github.com/naveedharri/baalda"
repo: "naveedharri/baalda"
license: "Apache-2.0"
language: "TypeScript"
created: "2026-07-14"
updated: "2026-12-11"
forks: 79
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 67402
archived: false
stars: 417
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/RoundtableSpace/status/2121260548406788184"]
fetched_at: "2026-12-11T18:24:09.655746+00:00"
---

# Baalda

## 出来ること

- 公式READMEによると、Baaldaはチーム向けのノート用デスクトップアプリ。ノートをローカルフォルダー内のMarkdownファイルとして保存し、複数人でリアルタイムに共同編集できると説明されている。Claude CodeやCodexなどのローカルエージェントはファイルを直接編集でき、クラウドエージェントはMCPで接続する。検索・リンク・タグはローカルで動作し、オフライン中の変更は再接続後に同期するとされる。これらはREADMEの説明であり、独立した動作検証ではない。

## 目的・背景

- READMEは、Markdownファイルを情報の正本とし、人・AI・チームメンバーの編集を同期するチーム向けの「second brain」と説明している。

## 依存関係

- セルフホスト用サーバーはNode.jsとPostgresを使用するとREADMEに記載。デスクトップアプリの依存関係の詳細はREADME本文に記載がない。

## 実行条件

- READMEではmacOS、Windows、Linux向けにアプリを配布すると案内している。ローカルエージェントはVaultフォルダーを指定して利用し、クラウドエージェントはMCPで接続する。セルフホストではNode.js、Postgres、Docker Composeを使う手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README掲載のセルフホスト手順は、`deploy/compose`へ移動し、`.env.example`を`.env`へコピーして`POSTGRES_PASSWORD`、`JWT_SECRET`、`BETTER_AUTH_URL`を設定し、`docker compose up -d`を実行する。起動後、アプリのサインイン画面でサーバーURLを設定する。MCP接続ではVault settings → MCPでトークンを作成し、READMEの例に従ってMCPサーバーを追加する。

## 変更履歴

- 2026-12-11: 初回登録
