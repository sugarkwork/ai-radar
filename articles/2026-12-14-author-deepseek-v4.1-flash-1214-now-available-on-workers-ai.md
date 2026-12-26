---
name: "DeepSeek V4.1 Flash 1214 now available on Workers AI"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "ベンチマーク値とタスク完了時間への効果はCloudflareの説明であり、独立した再現・実測は確認していない。利用にはWorkers PaidプランまたはプリペイドAI Gatewayクレジットが必要と記載されている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Romka2x/status/2132737924999315891"]
fetched_at: "2026-12-26T12:17:57.545159+00:00"
---

# DeepSeek V4.1 Flash 1214 now available on Workers AI

## テーマ

- Cloudflare Workers AIでDeepSeek V4.1 Flash 1214を提供開始したという公式変更履歴。モデルIDは`@cf/deepseek-ai/deepseek-v4.1-flash-1214`。

## 著者の主張

- Cloudflareは、並列ツール呼び出しによってツール呼び出しの往復とタスク完了時間を減らすと説明し、複数のベンチマーク値を掲載している。これらはCloudflareによる説明・報告であり、独立実測として確認されたものではない。

## 裏取り・注意点

- 同じ公式ページで、モデルの利用経路としてWorkers AI binding、REST API、OpenAI互換エンドポイント、AI Gatewayが案内されている。料金は入力100万トークンあたり$0.300、キャッシュ済み入力100万トークンあたり$0.006、出力100万トークンあたり$1.200。Workers PaidプランまたはプリペイドAI Gatewayクレジットが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Cloudflare Developers: DeepSeek V4.1 Flash 1214 now available on Workers AI](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/)

## 変更履歴

- 2026-12-26: 初回登録
