---
name: "Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches"
genre: "article"
url: "https://arxiv.org/abs/2612.16389"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "記載された性能値は論文著者の実験報告であり、独立検証結果ではない。対象は論文記載のGemma-4構成・評価条件で、一般的なモデルや環境への効果は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Wu005887/status/2131251859205800100"]
fetched_at: "2026-12-27T21:10:04.373414+00:00"
---

# Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches

## テーマ

- Gemma-4の長文コンテキスト推論でKVキャッシュをストリーミング量子化し、キャッシュ内の全グローバル位置を保持するTrans-KVを提案する論文。

## 著者の主張

- 著者は、ブロック単位のK–V整列に基づく表現選択と、観測済みprefix queryに基づくビット配分を説明している。論文の要旨では、384 bytes/token/KV headの設定で、2-bit KIVI系ベースラインに対するattention-output NMSEの幾何平均がDenseで64.8%、MoEで81.2%低下したと報告。16,384 tokens以下では448-byte設定がBF16に対する事前設定の非劣性マージンを満たし、128Kでは2設定のKVストレージがBF16論理ストレージの19.6–27.6%と報告する一方、未融合decoderは単一リクエストでBF16より遅いとしている。これらは著者の評価条件における報告値。

## 裏取り・注意点

- arXiv掲載の要旨と投稿履歴を確認。論文は著者Qifei Wuによる18ページの投稿で、v1提出日は2026-12-10。数値の独立再現や他のGemma-4以外の構成での有効性はこの確認では確かめていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨、著者、投稿日）：https://arxiv.org/abs/2612.16389

## 変更履歴

- 2026-12-27: 初回登録
