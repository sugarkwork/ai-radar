---
name: "Scaling Batch API: reliable and half-price inference at scale"
genre: "eval"
url: "https://openrouter.ai/blog/announcements/batch-api-update/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "料金削減率、処理時間、利用規模などの数値はOpenRouterによる自社サービスの報告で、独立検証は未確認。料金や性能はモデル・プロバイダー・キャッシュ条件などで変わる。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2136073494450581690"]
fetched_at: "2026-12-24T17:54:04.497448+00:00"
---

# Scaling Batch API: reliable and half-price inference at scale

## テーマ

- OpenRouter Batch APIを使った非同期推論の運用。バッチ送信、完了通知、結果のページ取得、prompt cachingとの併用を扱う。

## 著者の主張

- OpenRouterは、同期応答を急がない評価・分類・文書抽出などをBatch APIにまとめ、共通の長いプロンプトを先頭に置いてキャッシュを活用する方法を紹介している。記事の例では、1,000件の分類でキャッシュヒット率97.9%の場合、同社試算の合計料金が同期・キャッシュなしの$19.89からBatch併用時の$1.21になるとしている。実装例ではPOST /api/v1/batchesにcallback_urlとrequestsを渡し、大きな結果はGET /api/v1/batches/{id}/resultsでページ取得する。

## 裏取り・注意点

- 手順と数値はOpenRouter公式記事に記載された内容。性能・料金・利用規模の統計は記事執筆者によるサービス運用報告であり、独立した実測としては確認していない。キャッシュヒット率やモデル、プロバイダー等の条件で実際の費用・処理時間は変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenRouter公式記事「Scaling Batch API: reliable and half-price inference at scale」

## 変更履歴

- 2026-12-24: 初回登録
