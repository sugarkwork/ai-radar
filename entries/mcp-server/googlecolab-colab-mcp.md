---
name: "Colab-mcp"
genre: "mcp-server"
url: "https://github.com/googlecolab/colab-mcp"
repo: "googlecolab/colab-mcp"
license: "Apache-2.0"
stars: 2228
language: "Python"
created: "2025-10-24"
updated: "2026-06-23"
forks: 358
open_issues: 42
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 516
archived: false
flags: ["unverified"]
risk_notes: "README記載の対応条件は、クライアントがnotifications/tools/list_changedに対応し、端末上でローカル実行されること。投稿にあるAntigravity対応、GPU実行、ファイル転送の詳細はREADMEで確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/zhouuohzz/status/2131262200891269144"]
fetched_at: "2026-12-27T21:04:36.040753+00:00"
---

# Colab-mcp

## 出来ること

- ローカルのエージェントを、ブラウザー上のColabセッションに接続するMCPサーバー。READMEは対応条件として、クライアントが`notifications/tools/list_changed`をサポートし、利用端末上でローカル実行されることを挙げている。

## 目的・背景

- ローカルエージェントからブラウザー上のColabセッションを利用するためのブリッジとして説明されている。

## 依存関係

- READMEのセットアップでは`uv`をインストールする。

## 実行条件

- MCPクライアントが`notifications/tools/list_changed`に対応し、利用端末上でローカル実行される必要がある。READMEに記載された対応クライアント例はGemini CLI、Claude Code、Windsurf。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv`をインストールし、MCPクライアントの設定にサーバー名`colab-mcp`、コマンド`uvx`、引数`["git+https://github.com/googlecolab/colab-mcp"]`を追加する。READMEはMCP設定例でタイムアウトを30000ミリ秒としている。

## 変更履歴

- 2026-12-27: 初回登録
