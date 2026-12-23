---
name: "Browser Harness"
genre: "coding-agent"
url: "https://github.com/browser-use/browser-harness"
flags: ["unverified"]
risk_notes: "READMEのベンチマークは Codex とクラウドブラウザーを使用した著者側の測定。Claude Code・CursorやローカルChromeでの性能は当該測定の対象外。"
repo: "browser-use/browser-harness"
stars: 19569
forks: 1942
open_issues: 484
size_kb: 7500
language: "Python"
created: "2026-04-17"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 90
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133954136915808343"]
fetched_at: "2026-12-23T09:49:02.866358+00:00"
---

# Browser Harness

## 出来ること

- READMEによると、Claude Code、Codex、Cursorからログイン済みのChromeを操作し、ページ表示、クリック、入力、読み取り、ダウンロードができる。MCPクライアントには browser-use --cli-mcp で操作機能を公開する。

## 目的・背景

- Chrome DevTools Protocol（CDP）で実際のChromeに接続する。エージェントは不足する操作用ヘルパーをローカルの作業領域に作成する。READMEでは Browser Harness が Browser Use のエンジンになったと説明している。

## 依存関係

- READMEの推奨手順では uv で browser-use をインストールする。CursorのMCP設定例には uvx が登場する。

## 実行条件

- READMEでは Chrome 144以降のリモートデバッグ設定と Allow の承認を案内している。接続するとブラウザー全体にアクセスできるため、ログイン済みセッションの権限に注意。OSの対応範囲は添付READMEからは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uv tool install browser-use を実行する。
2. browser-use skill install でスキルを登録する。
3. chrome://inspect/#remote-debugging を開き、初回はリモートデバッグのチェックボックスを有効にして接続を承認する。
4. 接続できなければ browser-use --doctor の出力を確認する。
5. MCP経由の場合は browser-use --cli-mcp を使用する。

## 変更履歴

- 2026-12-23: 初回登録
