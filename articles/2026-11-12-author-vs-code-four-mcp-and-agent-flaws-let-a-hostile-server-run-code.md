---
name: "VS Code: four MCP and agent flaws let a hostile server run code"
genre: "article"
url: "https://theinjection.dev/items/microsoft-vscode-1-145-3-mcp-agent-cves/"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "記事は CVE-2026-120779 を CVSS 9.6 と記載。GitHub の Microsoft アドバイザリは 8.3、OSV の CVE レコードは 9.6 と表示しており、評価に差がある。実機での再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SeanMathena/status/2121619586332217546"]
fetched_at: "2026-12-21T08:55:36.713222+00:00"
---

# VS Code: four MCP and agent flaws let a hostile server run code

## テーマ

- VS Code の MCP クライアントとエージェントモードに関する脆弱性、および更新時の確認事項。

## 著者の主張

- The Injection は、1.145.3 が MCP 関連の3件とエージェント関連の1件を修正したと説明。未確認の MCP インストールリンクを開かず、サーバー設定を確認し、信頼できないリポジトリでは端末承認を維持するよう勧めている。

## 裏取り・注意点

- Microsoft の GHSA-66hq-jw93-462h は、1.145.2 以前の MCP elicitation 通知で、接続先が制御する内容がコマンドリンクとして解釈され、利用者のクリックで実行され得たと説明。1.145.3 で修正され、信頼できる MCP サーバーへの接続と不審な通知リンクの回避を推奨している。記事の CVSS と GitHub の表示値には差がある。実機での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [元記事](https://theinjection.dev/items/microsoft-vscode-1-145-3-mcp-agent-cves/)・[Microsoft アドバイザリ](https://github.com/microsoft/vscode/security/advisories/GHSA-66hq-jw93-462h)・[OSV CVE レコード](https://osv.dev/vulnerability/CVE-2026-120779)

## 変更履歴

- 2026-12-22: 初回登録
