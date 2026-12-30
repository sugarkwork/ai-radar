---
name: "The Expressive Power of Low-Rank Adaptation"
genre: "article"
url: "https://arxiv.org/abs/2310.17513"
published: "2023-10-26"
flags: ["unverified"]
risk_notes: "理論上の結果を扱う論文であり、個別モデルや実運用での有効性・再現性はこの資料だけでは確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138336217011732887"]
fetched_at: "2026-12-30T19:15:34.403810+00:00"
---

# The Expressive Power of Low-Rank Adaptation

## テーマ

- Low-Rank Adaptation（LoRA）の表現力を理論的に分析する論文。全結合ニューラルネットワークとTransformerを対象に、LoRAのrankと適応可能なモデルの関係を論じる。

## 著者の主張

- 著者らは、全結合ネットワークでは、LoRA rankが元モデルの幅と対象モデル・元モデルの深さの比から定まる閾値以上なら、より小さい対象モデルを表現できると示す。また、閾値未満のrankで生じる近似誤差を定量化し、Transformerでは埋め込みサイズの半分のrankで同じサイズの対象モデルへ適応できると述べている。これらは論文中の理論的主張であり、個別の学習設定での実測結果を意味しない。

## 裏取り・注意点

- arXiv掲載ページで題名、著者、投稿日、改訂履歴および要旨を確認。掲載ページは2023-10-26投稿、2026-12-29改訂のv4と記載している。論文は理論分析を中心としており、個別モデルでの実用性や再現性は別途確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2310.17513

## 変更履歴

- 2026-12-30: 初回登録
