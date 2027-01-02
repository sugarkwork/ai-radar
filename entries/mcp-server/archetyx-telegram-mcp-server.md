---
name: "Telegram MCP Server"
genre: "mcp-server"
url: "https://github.com/archetyx/telegram-mcp-server"
repo: "archetyx/telegram-mcp-server"
license: "MIT"
language: "Python"
created: "2025-10-21"
updated: "2026-12-07"
forks: 13
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 17
size_kb: 602
archived: false
stars: 30
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2129954074816839834"]
fetched_at: "2027-01-02T09:44:01.617654+00:00"
---

# Telegram MCP Server

## 出来ること

- READMEによると、TelegramからAIクライアントのセッションへ指示を送り、選択式の質問や承認要求に回答できます。セッションの状態・切替、作業結果やファイルの受信、ワークスペース内ファイルの閲覧・取得にも対応すると説明されています。

## 目的・背景

- デスクトップで起動したAIコーディングセッションを、Telegramのプライベートチャットから操作するMCPブリッジです。READMEは主な対象をAntigravityとし、Claude Code、Claude Desktop、Codexも挙げています。CodexについてはカスタムまたはサードパーティAPIエンドポイント利用時を想定すると記載されています。

## 依存関係

- Telegram Bot APIを利用し、専用ボットのBot Tokenと利用者本人の数値Telegram USER_IDが必要です。READMEはMCP対応クライアントの設定と、Python 3.10以降を示しています。

## 実行条件

- README記載の導入方法はuv、pip/pipx、またはuvxです。初回に `telegram-mcp-server setup` を実行してTelegramボット情報を設定し、検出されたAIクライアントを構成します。OS別の細かな対応範囲はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `uv tool install -U telegram-mcp-server`（またはpip/pipxで導入）→ `telegram-mcp-server setup` → 専用のプライベートTelegramボットを作成し、Bot Tokenと本人の数値USER_IDを設定 → AIクライアントを再起動。チャット内で `/tgbot once <task>` または `/tgbot [task]` を使います。

## 変更履歴

- 2027-01-02: 初回登録
