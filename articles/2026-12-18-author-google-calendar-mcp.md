---
name: "Google Calendar MCP サーバーの設定ガイド"
genre: "article"
url: "https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2131741629706891556"]
fetched_at: "2026-12-27T11:14:15.126618+00:00"
---

# Google Calendar MCP サーバーの設定ガイド

## テーマ

- Google CalendarのリモートMCPサーバーをAIアプリケーションに接続するための公式設定ガイド。カレンダーや予定の読み取り、予定の作成・更新・削除に対応するサーバーの設定手順を説明する。

## 著者の主張

- Googleの説明では、Calendar MCPはカレンダー一覧・予定・空き状況の取得に加え、予定の作成・更新・削除を行える。個人向けクイック設定、複数ユーザー向けのAPI・OAuth設定、AntigravityやClaude等の接続例、認証トラブルの対処手順が示されている。

## 裏取り・注意点

- Google公式ガイドに記載された設定手順と機能説明を確認した。OAuth 2.0クライアントにはAIエージェント向け設定が必要で、利用可能な操作は許可されたOAuthスコープやユーザー・管理者の承認ポリシーに依存する。ガイドはMCP form elicitationによる機微な操作の承認と、未信頼データ由来の間接プロンプトインジェクションへの注意も説明している。第三者環境での接続や操作は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google for Developers「Configure the Google Calendar MCP server」公式ガイド。ページ記載の最終更新日は2026-12-18 UTC。

## 変更履歴

- 2026-12-27: 初回登録
