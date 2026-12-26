---
name: "Zotero MCP Serverの配布版0.18.1に関するサプライチェーン攻撃報道"
genre: "article"
url: "https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "記事は、攻撃者が保守担当者の認証情報を使ったと観測されたことや、各OSでの挙動をセキュリティ研究者の報告として紹介している。最終ペイロードの機能など、記事中でも不明とされる点がある。個々の端末が影響を受けたかは、当時導入した配布版や端末側の記録から別途確認が必要。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/connect24h/status/2132610325044498579"]
fetched_at: "2026-12-26T12:44:34.267632+00:00"
---

# Zotero MCP Serverの配布版0.18.1に関するサプライチェーン攻撃報道

## テーマ

- zotero-mcp-serverの配布版0.18.1を通じたソフトウェアサプライチェーン攻撃について、対象版、起動条件、Windows/macOSで報告された挙動をまとめたセキュリティ記事。

## 著者の主張

- 記事は、2026年12月10日に正規のGitHubリリース経路が悪用され、0.18.1に隠されたダウンローダーが含まれたと報告。インストールだけではなく、設定ファイルが存在する環境でMCPクライアントなどから有効なCLIサブコマンドが実行されたときに起動すると説明している。macOSではZIPとアプリの展開、Windowsでは追加ペイロードの実行が研究者から報告されたとしている。

## 裏取り・注意点

- 記事本文が確認できる一次資料。技術的な挙動はSafeDep、Socket、Endor Labs、StepSecurityなどの研究者・組織の報告として区別されている。記事は、当該パッケージがZotero製・保守ではなく、Zotero公式MCPサーバーも存在しないと明記し、この点を反映して2026-12-16に記事を更新した。最終ペイロードの動作や侵入経路の詳細には未判明点が残る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [The Hacker News: Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html)

## 変更履歴

- 2026-12-26: 初回登録
