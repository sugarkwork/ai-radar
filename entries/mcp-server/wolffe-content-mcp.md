---
name: "Content MCP"
genre: "mcp-server"
url: "https://github.com/wolffe/content-mcp"
repo: "wolffe/content-mcp"
stars: 0
forks: 1
open_issues: 1
size_kb: 113
language: "PHP"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "GPL-3.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cipriangb/status/2133888048941117820"]
fetched_at: "2026-12-23T12:36:32.296961+00:00"
---

# Content MCP

## 出来ること

- PHPで動くWordPress用MCPサーバー。投稿・固定ページの一覧取得、本文取得、下書き作成、更新を提供する。公開、下書きへの変更、ゴミ箱への移動、復元、完全削除、分類、アイキャッチ、カスタムフィールド操作は設定で有効化する。接続ユーザーのWordPress権限も適用される。生HTMLやスクリプトを受け付けるため、作者はステージング環境と信頼できるクライアントの利用を推奨している。

## 目的・背景

- MCPクライアントからWordPressのコンテンツを操作する構成を学ぶための実装。AIモデルはクライアント側が提供し、WordPress側でユーザー認証と操作権限の判定を行う。

## 依存関係

- READMEによればWordPress 6.2以上、PHP 8.5以上、リモートHTTP・OAuth PKCE・動的クライアント登録に対応するMCPクライアントが必要。Composerパッケージ、WordPress内のモデルAPIキー、別サーバープロセスは不要とされる。

## 実行条件

- HTTPS、動作するパーマリンク、管理者アクセスが必要。対象テーブルにはInnoDBを使用し、投稿と固定ページのリビジョンを有効にする。接続と公開済みコンテンツの更新は初期状態で無効。GPL v3以降。実機での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ステージング環境の要件を確認する。2. 配布ZIPを使うか、READMEに従いwp-content/plugins/content-mcp/以下に全ファイルを配置する。3. PHPファイルをphp -lで確認してからプラグインを有効化する。4. 設定 → Content MCPで接続を有効化し、必要な操作権限のみ選ぶ。5. MCPクライアントをOAuthで接続し、同意画面を確認する。6. READMEの手順8の演習を参照する。権限追加時は再接続し、削除時はツール一覧を更新する。

## 変更履歴

- 2026-12-23: 初回登録
