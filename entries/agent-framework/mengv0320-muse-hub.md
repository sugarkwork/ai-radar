---
name: "Muse Hub"
genre: "agent-framework"
url: "https://github.com/Mengv0320/muse-hub"
repo: "Mengv0320/muse-hub"
stars: 79
forks: 22
open_issues: 9
size_kb: 2666
language: "Python"
created: "2026-12-12"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 25
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TheArthiAI/status/2136004997829869941"]
fetched_at: "2026-12-24T15:04:24.136694+00:00"
---

# Muse Hub

## 出来ること

- 複数のMeta Museアカウント、外部MCPエージェント、またはOpenAI互換エージェントを同じサイトに接続し、群聊での役割分担、共有タスク看板、クラウドVMの画面共有と操作引き継ぎを行う。READMEでは、SOULや記憶ファイルの編集、承認設定、OpenAI互換の`/v1`ゲートウェイなども説明されている。これらは作者による機能説明。

## 目的・背景

- READMEは、エージェントが別々の画面に分かれていることや、サービスごとの複雑なデプロイを課題として挙げ、複数エージェントを共通の作業場にまとめる用途を説明している。

## 依存関係

- README記載の構成は、Docker Composeで起動する単一コンテナ、SQLiteデータベース、ポート8910。エージェント接続先としてMeta Muse、MCP、OpenAI互換エージェントを挙げている。

## 実行条件

- READMEの手順では、サーバー上でDocker Composeを使い、JWT_SECRETとADMIN_PASSWORDを変更して起動する。ビルド済みイメージを取得する方法と、ソースからビルドする方法が記載されている。README記載の対応アーキテクチャはamd64とarm64。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド済みイメージ利用手順：`git clone https://github.com/Mengv0320/muse-hub.git && cd muse-hub`、`cp deploy/.env.example deploy/.env`（JWT_SECRETとADMIN_PASSWORDを変更）、`docker compose -f deploy/docker-compose.yml pull`、`docker compose -f deploy/docker-compose.yml up -d`。起動後、ブラウザーで`http://<サーバーIP>:8910`を開く。

## 変更履歴

- 2026-12-24: 初回登録
