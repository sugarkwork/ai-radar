---
name: "Claude Code MCP ドキュメント"
genre: "mcp-server"
url: "https://code.claude.com/docs/en/mcp"
pricing: "unknown"
pricing_detail: "MCP公式文書に料金の記載はない。Claude Codeの利用には対応するプランまたはConsoleアカウント等が必要で、実際の費用は利用形態や接続先に依存する。"
signup_required: "Claude Code自体の利用にはPro、Max、Ultra、Team、Enterprise、またはConsoleアカウントが必要。MCPサーバーへの登録・認証は接続先の方式による。"
flags: ["unverified"]
risk_notes: "投稿にある社内ログの誤り発見・修正の逸話や導入後の効果は、この資料では独立に確認できない。MCPサーバー側の利用料金や認証条件は接続先によって異なる。"
type: "link"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/scarfpinkgirl/status/2122331456978526331"]
fetched_at: "2026-12-22T00:00:00Z"
---

# Claude Code MCP ドキュメント

## 目的

- Claude CodeをModel Context Protocol（MCP）経由で外部ツール、データソース、データベース、APIへ接続するための公式リファレンス。

## 何ができるか

- 公式資料は、MCPサーバー接続後に、課題管理ツールの情報を使った実装、監視データ分析、データベース検索、外部イベントへの応答などをClaude Codeに依頼できる例を挙げる。これは資料に説明された機能例であり、投稿にあるAnthropic社内のログ調査・修正事例を裏付けるものではない。手順例として、HTTPサーバーは `claude mcp add --transport http <name> <url>`、ローカルstdioサーバーは `claude mcp add --transport stdio <name> -- <command> [args...]` で追加でき、`claude mcp list` または `claude mcp get <name>` で状態を確認できる。利用前にサーバーを信頼できるか確認するよう公式資料が注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- MCP公式文書には料金表や一律の料金条件は記載されていない。Claude Codeの利用には対応するプランまたはConsoleアカウント等が必要で、接続先サーバーの料金も別途あり得るため、料金は利用形態・接続先に依存し、この資料だけでは確定できない。

## 登録の要否

- Claude Codeの利用にはPro、Max、Ultra、Team、Enterprise、またはConsoleアカウントが必要と公式セットアップ文書にある。MCPサーバーの追加手順自体はClaude Code内のコマンドで示されているが、接続先によってOAuthやAPIキー等の認証が必要となるため、接続先サービスへの登録要否は一律には定まらない。

## 変更履歴

- 2026-12-22: 初回登録
