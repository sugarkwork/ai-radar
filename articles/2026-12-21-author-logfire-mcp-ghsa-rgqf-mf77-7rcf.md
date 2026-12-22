---
name: "Logfire MCP連携のメッセージテンプレート注入（GHSA-rgqf-mf77-7rcf）"
genre: "article"
url: "https://github.com/pydantic/logfire/security/advisories/GHSA-rgqf-mf77-7rcf"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記載内容はアドバイザリの報告に基づく。実環境での再現性・実用上の影響は独立に確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135379350262563257"]
fetched_at: "2026-12-22T18:04:31.477057+00:00"
---

# Logfire MCP連携のメッセージテンプレート注入（GHSA-rgqf-mf77-7rcf）

## テーマ

- Logfire の MCP 連携で、信頼できない MCP サーバーが通知するツール名をメッセージテンプレートに取り込むことによるテンプレート注入の脆弱性。

## 著者の主張

- アドバイザリによると、影響対象は logfire 3.12.0 以上 6.0.1 未満。`logfire.instrument_mcp()` と `mcp` パッケージのバージョン1を使い、信頼できない MCP サーバーのツールを呼び出す場合に影響する。情報開示、条件によっては任意コード実行、特定の複雑な書式指定によるサービス拒否につながる可能性があると説明されている。修正版は 6.0.1。回避策として、信頼できる MCP サーバーだけに接続するか、ツール名を `[a-zA-Z0-9_-]+` などのパターンで検証する方法が示されている。

## 裏取り・注意点

- これは Logfire リポジトリの公式セキュリティアドバイザリに記載された条件・影響・回避策であり、独立した実機検証結果ではない。アドバイザリは `mcp` バージョン2では影響しないとし、修正コミット `4736771` と、メッセージテンプレートの書式処理をさらに制限したコミット `137643a`（6.0.1）および `0cac3ba`（6.1.0）を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Logfire公式セキュリティアドバイザリ](https://github.com/pydantic/logfire/security/advisories/GHSA-rgqf-mf77-7rcf)

## 変更履歴

- 2026-12-22: 初回登録
