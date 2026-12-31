---
name: "High-Fidelity Image Matting with Pixel-Space Diffusion Transformers (PixelMatte)"
genre: "article"
url: "https://arxiv.org/abs/2611.34929"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "ベンチマーク値と効果は論文著者の報告であり、独立実測ではない。公式READMEでは推論コードと重みの公開を確認したが、この候補は論文記事として登録。README記載の実行条件はPython 3.12、PyTorch 2.10、CUDA 12.8、HiDream-8Bで2048×2048入力時約18 GB、PRX-7Bで1024×1024入力時約16 GBのGPUメモリ。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2126043060924785111"]
fetched_at: "2026-12-31T14:02:47.333073+00:00"
---

# High-Fidelity Image Matting with Pixel-Space Diffusion Transformers (PixelMatte)

## テーマ

- 画像mattingで、画像とtrimapから細部を保ったalpha matteを推定するPixelMatteを提案する研究論文。

## 著者の主張

- 著者らは、入力画像・trimap・noisy alpha matteをバックボーン固有のpatch embeddingで空間整列したpixel-space tokenとして扱い、VAE、追加のcondition encoder、adapterを使わず単一forward passでmatteを予測すると説明する。LayerShiftは未知領域のtokenに各transformer層ごとの学習ベクトルを加えて広域のopacityを調整し、High-Pass Refinerは予測matteの境界を局所補正する。PRX-7BとHiDream-O1-Image 8Bを4ベンチマークで評価し、P3M-500-NPとAM-2KではRenderMatte比でSADおよびgradient errorを24–44%削減したと報告している。これらは論文中の著者報告。

## 裏取り・注意点

- 論文の公開日は2026-11-25。著者の公式GitHub READMEには推論・評価コードと2種類のcheckpoint、オンラインdemoを2026-11-27に公開したと記載されている。READMEの実行条件はPython 3.12、PyTorch 2.10、CUDA 12.8で、推論時のGPUメモリ目安はHiDream-8Bの2048×2048入力で約18 GB、PRX-7Bの1024×1024入力で約16 GB。README上ではコードと重みはApache-2.0、同梱HiDream由来コードはMITライセンスを保持するとされる。ここでは実行や独立再現は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日・手法・評価: https://arxiv.org/abs/2611.34929
著者のプロジェクトページ: https://white-yc.github.io/pixelmatte/
著者の公式GitHub README（公開状況・実行条件・ライセンス）: https://github.com/White-YC/pixelmatte

## 変更履歴

- 2026-12-31: 初回登録
