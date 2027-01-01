---
name: "Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training"
genre: "other"
url: "https://arxiv.org/abs/2612.37545"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "論文中の性能・計算量は著者らの報告であり、独立した再現や実測は確認していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137683877279985678"]
fetched_at: "2027-01-01T17:39:13.937877+00:00"
---

# Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training

## テーマ

- Basil 1Bの構成と、計算資源を抑えた拡散言語モデルの学習・推論手順を扱う研究論文。

## 著者の主張

- 著者らは、10億パラメータのブロック拡散言語モデルをスクラッチ学習し、数学・コード・科学の推論に用いたと報告している。本文では、32トークン単位のuniform-state diffusion、層の反復利用、self-conditioning、教師ありファインチューニング後の強化学習、専門モデルのマージを説明する。学習データ量やGPU時間、ベンチマーク精度、推論速度の数値も著者らによる報告である。

## 裏取り・注意点

- 論文の要旨と公開日をarXivの書誌ページで確認。著者らが説明する構成・学習工程は論文自体を出典とする。性能・計算量の主張について、ここでは独立再現や実機測定を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.37545

## 変更履歴

- 2027-01-01: 初回登録
