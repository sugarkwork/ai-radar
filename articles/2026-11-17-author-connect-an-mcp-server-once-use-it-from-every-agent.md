---
name: "Connect an MCP server once, use it from every agent"
genre: "mcp-server"
url: "https://depot.dev/blog/mcp-in-managed-agents"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "機能説明および社内利用例はDepotによる記述。独立した動作検証は確認していないため、実用性・再現性は未確認（unverified）。記事ではMCP対応プロバイダーとしてAmp、Claude Code、Claude Managed Agents、Devin、OpenAIを挙げる一方、ネイティブMCPツールとして列挙する箇所はAmp、Claude Code、Codex。対象範囲は記事記載の通り。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/kylegalbraith/status/2132622990571368924"]
fetched_at: "2026-12-26T12:30:19.543761+00:00"
---

# Connect an MCP server once, use it from every agent

## テーマ

- Depot Managed AgentsでMCPサーバーをプロバイダー接続に一度設定し、その接続の実行から共有利用する方法。

## 著者の主張

- Depotは、接続にMCPサーバーを追加してOAuthログインまたはトークンヘッダーを設定すれば、接続上の各実行がツールを利用できると説明している。組織レベルのサーバーは複数のプロバイダー接続で共有され、接続単位で追加したサーバーはその接続の実行に限られるという。記事では、トークンをサンドボックスに渡さずDepotのMCPプロキシ経由で上流へ接続すること、リモートHTTPSのみ対応しローカルstdioは非対応であることも説明。設定手順はDepotのManaged Runsで接続のrun settingsを開き、MCP serversから名前とHTTPS URLを追加し、OAuthログインまたはトークンヘッダーを設定する。Claude Managed Agentsではsystem promptにdepot-mcpコマンドを記述、Devinでは独自MCP設定への登録、OpenAIでは環境設定にcapability_directoriesを追加する手順も記載されている。

## 裏取り・注意点

- Depot公式ドキュメントの「Use MCP servers in runs」でも、接続設定、HTTPS URL、OAuthまたはrun secretを使ったトークンヘッダー、およびエージェント別の利用方法を確認。記事の利用例やセキュリティ・効果の説明はDepotの主張であり、独立した実測結果ではない。記事内ではMCP対応接続にAmp、Claude Code、Claude Managed Agents、Devin、OpenAIを挙げる一方、ネイティブツール表示の箇所ではAmp、Claude Code、Codexと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Rob Stolarz（Depot）「Connect an MCP server once, use it from every agent」。記事記載の公開日: 2026-11-17。Depot公式ドキュメント「Use MCP servers in runs」。

## 変更履歴

- 2026-12-26: 初回登録
