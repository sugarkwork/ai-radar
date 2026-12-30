---
name: "KV-Kashin: Codebook-Free Two-Bit KV-Cache Compression"
genre: "eval"
url: "https://arxiv.org/abs/2612.44913"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "性能値は著者らが論文で報告した評価結果で、独立した再現確認はしていない。H200・SGLangでの結果を他のGPU、モデル、負荷条件に一般化できるかは未確認。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138198414890336277"]
fetched_at: "2026-12-30T15:53:09.717382+00:00"
---

# KV-Kashin: Codebook-Free Two-Bit KV-Cache Compression

## テーマ

- KVキャッシュのキーを約2bit/要素で圧縮し、デコード時のコードブック参照を使わずに直接スコア計算する手法「KV-Kashin」の提案と評価。

## 著者の主張

- 著者らは、クエリ重み付き符号精緻化、固定ランダム化DCT基底、誤差を測定して選ぶヘッド単位の変換を組み合わせたと説明している。論文の要約では、単一H200上の独自SGLangサーバーでBF16比6.9倍のKV容量、最大1.3倍のエンドツーエンド処理量、定常デコード速度最大2.26倍を報告。32K RULER-13では90.8%、NOVA-KVでは90.1%としている。これらは論文著者による評価結果。

## 裏取り・注意点

- 論文本文には方式の数式・処理手順と、エンコーダおよびSGLangサーバーの実験説明がある。評価結果の適用範囲は論文記載のモデル、ハードウェア、負荷、ベンチマーク条件に依存する。独立した実装確認や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページとHTML本文。公開日はarXivページに「Submitted on 28 Dec 2026」と記載。

## 変更履歴

- 2026-12-30: 初回登録
