---
name: "Hummingbot MCP & Skills"
genre: "mcp-server"
url: "https://hummingbot.org/mcp/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "公式ページは注文・スワップ・ボット配備などの実行機能を説明し、MCPを特権的な制御面として扱うよう注意している。実運用ではAPIを公開IPから到達できないようTailscaleの背後に置くことを推奨。利益や取引成績の根拠は示されておらず、ここに記した機能は公式資料の説明であり独立実測ではない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/_hummingbot/status/2138273924505129162"]
fetched_at: "2026-12-30T14:05:37.038440+00:00"
---

# Hummingbot MCP & Skills

## テーマ

- Hummingbot APIをAIアシスタントから自然言語で操作するMCPサーバーの公式案内。

## 著者の主張

- Hummingbotの説明では、MCPサーバーはポートフォリオ残高、注文履歴、市場価格、資金調達率などの情報取得と、注文、ポジション管理、スワップ、ボット配備、複数段階の取引ワークフローに対応する。公式ページはClaude Code、Claude Desktop、Gemini CLI、Codex CLIを対応クライアントとして列挙している。

## 裏取り・注意点

- 機能と利用例は公式ページに記載された内容で、独立した実機検証や取引成績の確認ではない。ページは本番環境でHummingbot APIを公開IPから到達可能にせず、Tailscaleの背後に置くよう推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hummingbot公式ドキュメント: https://hummingbot.org/mcp/

## 変更履歴

- 2026-12-30: 初回登録
