---
name: "PixGR: Pixel-Space Generative Decoding for Fast Feed-Forward 3D Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2610.31908"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "手法・性能値は著者らの論文およびプロジェクトページの報告で、独立実測ではない。公式GitHub READMEではコードは「coming soon」とされ、実装の利用条件や再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131713173849878690"]
fetched_at: "2026-12-27T09:55:11.923159+00:00"
---

# PixGR: Pixel-Space Generative Decoding for Fast Feed-Forward 3D Reconstruction

## テーマ

- PixGRは、入力画像とカメラ姿勢から、観測済み視点と指定した目標視点をまとめて表現する3D Gaussian再構成手法。論文では、観測画像を一度シーン潜在表現に符号化し、ノイズを含む目標視点画像とカメラ情報を条件に、共有されたGaussian表現を生成する構成を説明している。

## 著者の主張

- 著者らは、ピクセル空間のflow matchingと軽量なDiTデコーダを使い、目標視点を追加して生成することで、観測が弱い領域の形状・見た目を改善できると報告。プロジェクトページの2-view RE10K評価では、補間PSNRが28.54 dB、外挿PSNRが26.03 dBで、外挿のReconSplatは23.98 dB。A100で3〜48の新規視点を扱った推論時間比較も掲載されている。これらは著者らの評価条件における報告値。

## 裏取り・注意点

- arXivに論文の著者、概要、提出日を確認。著者らのプロジェクトページにも手法説明と評価表がある。公式GitHub READMEはコード公開予定としており、現時点で実装・実行環境は確認できない。数値や改善効果は著者らの報告であり、独立した再現・実測は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2610.31908) · [著者らのプロジェクトページ](https://ranrhuang.github.io/pixgr/) · [公式GitHub README](https://github.com/ranrhuang/PixGR)

## 変更履歴

- 2026-12-27: 初回登録
