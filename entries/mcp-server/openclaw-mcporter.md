---
name: "MCPorter"
genre: "mcp-server"
url: "https://github.com/openclaw/mcporter"
flags: ["unverified"]
risk_notes: "元投稿の月額1万ドル削減、完全自律運用、10エージェント構成について、MCPorterのREADMEには裏付けがない。"
repo: "openclaw/mcporter"
stars: 5181
forks: 377
open_issues: 6
size_kb: 56390
language: "TypeScript"
created: "2025-11-05"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 67
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:09:13.478966+00:00"
---

# MCPorter

## 出来ること

- MCPサーバーとツールの一覧表示、ツール呼び出し、リソース取得ができる。設定の自動取り込み、OAuth、単独CLIやTypeScriptクライアントの生成、セッションの記録・再生にも対応するとREADMEは説明している。

## 目的・背景

- 開発者やコーディングエージェントが、同じMCPツールをターミナル、スクリプト、生成したCLIから利用できるようにするTypeScriptランタイム兼コマンドラインツール。stdio、Streamable HTTP、旧SSEに接続する。

## 依存関係

- npm経由の利用にはNode.js 24以上が必要。開発にはリポジトリ指定版のpnpmを使用する。接続先のMCPサーバーによっては認証や個別の起動コマンドが必要。

## 実行条件

- READMEでは開発時にNode.js 24または26を使用し、CIはNode.js 24をLinux・macOS・Windows、26をLinuxで確認すると説明している。外部ホスト型サーバーのライブテストは任意。対話型CLIはフォームやURLの要求に応答できるが、ヘッドレスおよびデーモン管理の呼び出しでは拒否する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24以上の環境で `npx mcporter --version` を実行する。
2. `npx mcporter list https://mcp.context7.com/mcp --brief` で公開サーバーのツールを確認する。
3. `npx mcporter call https://mcp.context7.com/mcp.resolve-library-id query="React hooks docs" libraryName=react` でツールを呼び出す。
4. 継続利用する場合は `npm install -g mcporter` で導入できる。

## 変更履歴

- 2026-12-25: 初回登録
