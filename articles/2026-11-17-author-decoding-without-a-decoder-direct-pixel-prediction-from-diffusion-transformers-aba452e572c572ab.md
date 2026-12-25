---
name: "Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers"
genre: "article"
url: "https://arxiv.org/abs/2611.22287"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "性能値と比較結果は論文著者による報告で、ここでは独立実測していない。プロジェクトページではコードは「coming soon」とされ、手元での再現性は未確認。MiniMax-H3への適用も論文中で予備的結果と明記されている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123740639804207248"]
fetched_at: "2026-12-25T20:52:46.836978+00:00"
---

# Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers

## テーマ

- 拡散Transformerの最終トークンから画素を直接予測し、潜在拡散モデルのデコーダを置き換える Decoding Without a Decoder（DWD）。

## 著者の主張

- 著者らは、既存のdenoising headでサンプリング軌道を維持し、並列に追加した線形DWD headで最終画素を予測する方法を提案。微調整ではTransformer末尾の数ブロックと出力headを更新し、画素品質損失と事前モデルへの軌道アンカリング損失を使う。論文のWan2.1 14B評価ではwarping errorが1.52から1.18へ低下（著者報告で23%減）。FLUX.2 klein Base 9BのLongTextスコアは0.909から0.908、同比較の学習費用はDWDが350、AsymFlowが1,100 H100 GPU-hours。AnisoFlow-H/16のImageNet FIDは1.55から1.43。

## 裏取り・注意点

- arXiv本文に構成、損失、微調整の対象、評価設定と表があり、具体的な方法を確認できる。数値は論文内の著者報告であり独立検証ではない。著者のプロジェクトページはコードを「coming soon」と表示。論文のMiniMax-H3結果は予備的で、最適なrefiner構成が未確定とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・実験表: https://arxiv.org/html/2611.22287v2
著者プロジェクトページ: https://hanshengchen.com/dwd/

## 変更履歴

- 2026-12-25: 初回登録
