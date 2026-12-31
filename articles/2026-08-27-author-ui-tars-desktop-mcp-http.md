---
name: "UI-TARS-desktop の MCP サーバーにおける認証なし HTTP 公開の脆弱性"
genre: "article"
url: "https://www.vulncheck.com/advisories/ui-tars-desktop-agent-infra-mcp-servers-bind-every-interface-without-authentication-exposing-arbitrary-command-execution"
published: "2026-08-27"
flags: ["unverified"]
risk_notes: "npm の公開ページでは commands パッケージの latest は 1.2.29 と確認できた。filesystem パッケージの同じ時点の配布内容、および実環境での悪用状況は独立には確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/imanari_satoshi/status/2138266465694519747"]
fetched_at: "2026-12-31T19:06:55.765962+00:00"
---

# UI-TARS-desktop の MCP サーバーにおける認証なし HTTP 公開の脆弱性

## テーマ

- UI-TARS-desktop に含まれる @agent-infra/mcp-server-commands と @agent-infra/mcp-server-filesystem の HTTP 起動時の待ち受け設定と認証欠如に関する脆弱性。

## 著者の主張

- VulnCheck は、HTTP サーバーの待ち受け先が既定で全インターフェースとなり、認証ミドルウェアも適用されないため、到達可能なクライアントが commands サーバー経由でコマンドを実行でき、filesystem サーバー経由でファイルを読み書きできると説明している。修正コミット c2ad42e3eb9b27830db41a3e6f51ca7179d9b168 では既定値が 127.0.0.1 に変更された一方、パッケージ版は 1.2.4 のままだったとしている。

## 裏取り・注意点

- VulnCheck のアドバイザリには CVE-2026-81735、CVSS 10.0、VulnCheck KEV 掲載の記載がある。アドバイザリ本文は、既定の待ち受け先、認証ミドルウェアの適用条件、各サーバーの機能、修正コミットを具体的に説明している。npm の commands パッケージページでは version 1.2.29 が latest と表示されている。MCP の 2025-06-18 Transport 仕様は Origin 検証を MUST、ローカル実行時の localhost 限定待ち受けと全接続の認証を SHOULD と記載している。したがって、投稿文にある後二者を「仕様上の必須要件」とする表現は強すぎる。VulnCheck の説明と公開資料に基づく記事内容であり、ここでは実機検証や侵害の独立確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VulnCheck advisory](https://www.vulncheck.com/advisories/ui-tars-desktop-agent-infra-mcp-servers-bind-every-interface-without-authentication-exposing-arbitrary-command-execution) · [npm: @agent-infra/mcp-server-commands](https://www.npmjs.com/package/%40agent-infra/mcp-server-commands) · [MCP Transports specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)

## 変更履歴

- 2026-12-31: 初回登録
