---
name: "PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090"
genre: "article"
url: "https://arxiv.org/abs/2611.37942"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "投稿のMATH-500 79.9%は論文本文では更新500時点の値で、LoGRAとの比較値。著者らの実験報告であり、独立実測ではない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/summerAI_O/status/2127413981732331576"]
fetched_at: "2026-12-01T05:38:05.240694+00:00"
---

# PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090

## テーマ

- 強化学習による言語モデルの検証可能報酬学習（RLVR）で、勾配と重み更新のメモリ使用量を抑える手法PocketRLを提案する論文。

## 著者の主張

- 著者らは、活性化に合わせた低ランク勾配圧縮ActGRAと、16-bit重みに丸め残差を保持する方法を組み合わせた。論文では、7Bモデルの学習メモリを従来の密な学習に比べ84%削減し、単一RTX 5090で学習できたと報告している。MATH-500の79.9%は更新500時点のActGRAの値で、同条件のLoGRAは77.6%。

## 裏取り・注意点

- arXiv本文は、7Bモデルの評価にQwen2.5-Math-7B、MATH由来の学習データ、3つの乱数シードを使ったと記載する。MATH-500は8サンプルの平均正答率（avg@8、temperature 1）として評価されている。7.3時間や費用などの数値は著者らの実験・推定であり、独立に確認された結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2611.37942)（公開日、概要、コード公開の記載）。[論文本文](https://arxiv.org/html/2611.37942v1)（手法、評価条件、結果）。

## 変更履歴

- 2026-12-04: 初回登録
