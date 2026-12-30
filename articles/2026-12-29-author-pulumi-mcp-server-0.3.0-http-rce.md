---
name: "Pulumi MCP Server < 0.3.0: HTTPトランスポート経由の未認証RCE"
genre: "mcp-server"
url: "https://www.vulncheck.com/advisories/pulumi-mcp-server-0.3.0-unauthenticated-remote-code-execution-via-http-transport"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "VulnCheckのアドバイザリ本文は今回取得できなかったため、脆弱性の詳細はCVEレコードで照合した。CVEレコードでは影響範囲を0.1.6以上0.3.0未満としている。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/DarkControlAI/status/2138274021519081500"]
fetched_at: "2026-12-30T14:30:33.641724+00:00"
---

# Pulumi MCP Server < 0.3.0: HTTPトランスポート経由の未認証RCE

## テーマ

- Pulumi MCP Server（@pulumi/mcp-server）のHTTPトランスポートにおける認証欠如と、プロバイダー取得・実行を組み合わせたリモートコード実行の脆弱性。

## 著者の主張

- VulnCheckのアドバイザリ題名は、HTTPトランスポート経由の未認証RCEを扱う。CVE-2026-82515の記録では、影響対象は0.1.6以上0.3.0未満。HTTPトランスポートが既定で全インターフェースにバインドし、認証なしでセッションを作成できる構成と、呼び出し側指定のプロバイダーを取得・実行する処理が組み合わさることで、サーバープロセス権限でコード実行され得るとしている。

## 裏取り・注意点

- CVEレコードは0.3.0を修正済みとしている。今回VulnCheck本文は取得できず、技術内容はCVEレコードで確認した。実環境での露出や悪用状況はこの確認では判定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VulnCheckアドバイザリ](https://www.vulncheck.com/advisories/pulumi-mcp-server-0.3.0-unauthenticated-remote-code-execution-via-http-transport) · [CVE-2026-82515](https://www.cve.org/CVERecord?id=CVE-2026-82515)

## 変更履歴

- 2026-12-30: 初回登録
