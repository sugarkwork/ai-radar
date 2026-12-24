---
name: "obsidian-local-rest-api"
genre: "mcp-server"
url: "https://github.com/coddingtonbear/obsidian-local-rest-api"
repo: "coddingtonbear/obsidian-local-rest-api"
stars: 3314
forks: 371
open_issues: 0
size_kb: 4327
language: "TypeScript"
created: "2022-01-25"
updated: "2026-11-27"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 34
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:32:39.840352+00:00"
---

# obsidian-local-rest-api

## 出来ること

- Obsidian vaultのノートやバイナリファイルを読み取り・作成・更新・削除できる。見出し、ブロック参照、frontmatterキーを指定した部分更新、全文検索やJsonLogicによる検索、タグ一覧、Obsidianコマンドの実行、ファイルを開く操作にも対応するとREADMEに記載されている。REST APIと組み込みMCPサーバーが同じ基本機能を公開する。

## 目的・背景

- スクリプト、ブラウザー拡張、AIエージェントからObsidian vaultへアクセスするためのインターフェースを提供する。READMEでは、リクエストはローカル生成証明書を使うHTTPSで提供され、APIキー認証で保護されると説明している。

## 依存関係

- READMEのClaude Desktop接続例では、HTTP MCPサーバーへのブリッジにmcp-remoteを使い、Node.jsが必要とされている。他のクライアントや利用形態の依存関係は、ここに提供されたREADMEの記載範囲では確定できない。

## 実行条件

- Obsidianにプラグインをインストールして有効化し、Settings → Local REST APIからAPIキーと証明書を確認する。MCP接続ではAuthorizationヘッダーによるBearer token認証が必要。READMEはClaude Code、Claude Desktop、Cursorの設定例を掲載し、その他はStreamable HTTP transport対応クライアントを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Obsidianにプラグインをインストールして有効化する。2. Settings → Local REST APIでAPIキーと証明書を確認する。3. 利用するMCPクライアントにサーバーをHTTP接続として追加し、AuthorizationヘッダーにAPIキーを設定する。証明書を信頼させるか、設定でHTTPサーバーを有効化する方法もREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
