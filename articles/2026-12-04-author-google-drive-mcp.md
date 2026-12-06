---
name: "Google Drive MCP サーバーの設定ガイド"
genre: "mcp-server"
url: "https://developers.google.com/workspace/drive/api/guides/configure-mcp-server"
published: "2026-12-04"
flags: []
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
risk_notes: ""
sources: ["https://x.com/ai_edisonZ/status/2129138709715185741"]
fetched_at: "2026-12-06T08:37:28.451247+00:00"
---

# Google Drive MCP サーバーの設定ガイド

## テーマ

- Google DriveのリモートMCPサーバーをGoogle AntigravityやClaudeなどのAIアプリから利用するための公式設定ガイド。

## 著者の主張

- Googleの説明では、Drive MCPサーバーはファイル検索・読み取り・更新などの操作を提供し、ユーザー権限とデータガバナンス制御を引き継ぐ。OAuthスコープやユーザー・管理者の承認ポリシーにより、実行可能な操作が制限される。

## 裏取り・注意点

- 公式ガイドには、個人利用向けQuick setupでOAuthクライアントを作成する手順と、手動でGoogle Drive APIおよびDrive MCP APIを有効化し、OAuth同意画面・スコープを設定して接続する手順が掲載されている。接続先は https://drivemcp.googleapis.com/mcp/v1、トランスポートはStreamable HTTP、認証はOAuth 2.0。Googleは非信頼コンテンツ由来の間接プロンプトインジェクションによってDrive内データが読み取り・変更・削除され得ると説明し、信頼できるツールの利用と実行内容の確認を推奨している。ここに記した機能・リスクは公式文書の説明であり、独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google for Developers, “Configure the Google Drive MCP server” — https://developers.google.com/workspace/drive/api/guides/configure-mcp-server

## 変更履歴

- 2026-12-06: 初回登録
