---
name: "PennyGS: Full Resolution 3DGS Training in Minutes on Consumer GPUs"
genre: "article"
url: "https://arxiv.org/abs/2611.27525"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "速度・メモリ・品質の数値は論文著者によるベンチマーク報告であり、独立実測ではない。論文ページにはコード公開先を確認できず、再現性や実用条件は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2125088520830394687"]
fetched_at: "2026-12-27T21:24:13.199242+00:00"
---

# PennyGS: Full Resolution 3DGS Training in Minutes on Consumer GPUs

## テーマ

- PennyGSによる3D Gaussian Splatting（3DGS）の4Kフル解像度学習。

## 著者の主張

- 著者らは、平坦なRGB色と方向性のある円錐状opacityを持つsplat、投影・キー出力や逆投影・疎なAdam更新の融合、ストライド付き画素サンプリング、近似tile SSIM lossなどを導入したと説明している。論文の要旨では、標準の30,000 step条件でMip-NeRF 360とTanks&Templesの4K設定を4種類のGPUで評価し、競合10手法中で最速、比較手法の最速値に対して少なくとも3.9倍、ピークGPUメモリ2 GB未満と報告。RTX 3060でMip-NeRF 360の1シーンを6分25秒で学習したとも記載している。

## 裏取り・注意点

- 手法と数値は論文要旨に記載された著者報告。ここでは独立実測、品質の詳細、実行手順、コード公開状況を確認できていないため、再現性や実運用での性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。Submitted on 20 Nov 2026。

## 変更履歴

- 2026-12-27: 初回登録
