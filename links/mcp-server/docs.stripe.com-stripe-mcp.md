---
name: "Stripe MCP"
genre: "mcp-server"
url: "https://docs.stripe.com/mcp"
pricing: "unknown"
pricing_detail: "MCPサーバー自体の料金はこの資料に記載なし。Stripe APIの利用料金についてもこのページでは確認できない。"
signup_required: "StripeアカウントへのOAuth認証、またはAgent API keyが必要。Claude Codeでは接続後に/mcpからOAuth認証できる。"
flags: []
type: "link"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2131276901343740025"]
fetched_at: "2026-12-27T20:34:59Z"
---

# Stripe MCP

## 目的

- AIエージェントをStripe APIおよびStripeのドキュメント・サポート記事検索に接続する公式MCPサーバー。

## 何ができるか

- Stripe APIメソッドの検索・詳細参照、GETによる読み取り、POST/PATCH/PUT/DELETEによる書き込みに対応。顧客・商品・支払いリンクなどの操作や、Stripeドキュメント検索が掲載されている。Claude Codeでは `claude mcp add --transport http stripe https://mcp.stripe.com/` で登録し、`/mcp` からOAuth認証する手順がある。書き込み操作を含むため、公式資料はMCPクライアントのツール承認設定を有効にするよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式MCP資料にサーバー料金の記載は確認できない。

## 登録の要否

- StripeアカウントでOAuth認証するか、Agent API keyを設定する。Claude CodeのOAuth手順では接続後に`/mcp`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
