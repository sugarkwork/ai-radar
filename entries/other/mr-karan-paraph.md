---
name: "Paraph"
genre: "other"
url: "https://github.com/mr-karan/paraph"
repo: "mr-karan/paraph"
license: "AGPL-3.0"
stars: 241
language: "Rust"
created: "2026-12-01"
updated: "2026-12-22"
forks: 6
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11544
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2137368716887138391"]
fetched_at: "2026-12-28T11:13:23.744252+00:00"
---

# Paraph

## 出来ること

- サーバー上でMarkdown文書をリアルタイム共同編集する。リッチテキストとMarkdownソースの両方を扱い、提案モード、コメント、承認、バージョン履歴を提供するとREADMEに記載。MCP経由でエージェントが変更を提案でき、権限設定により提案専用にできる。

## 目的・背景

- READMEは、AIエージェントの変更を人がレビューして決められる共同編集環境として説明している。

## 依存関係

- Docker ComposeでSQLiteまたはPostgreSQLを利用できる。ソースから試す手順ではNix開発環境、`just web-install`、`just release`を使用する。

## 実行条件

- Dockerイメージはlinux/amd64とlinux/arm64向け。リリースバイナリはLinux x86_64・arm64とmacOS Apple silicon向け。サーバーは127.0.0.1:8080で待ち受け、READMEはTLSリバースプロキシの利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のSQLite構成では、リポジトリをcloneし、`deploy/.env`に公開URLとローカル管理者のメール・パスワードを設定してから、`docker compose --env-file deploy/.env -f deploy/docker-compose.sqlite.yml up -d`を実行する。独自ドメインを使い、TLSリバースプロキシを設定する。

## 変更履歴

- 2026-12-28: 初回登録
