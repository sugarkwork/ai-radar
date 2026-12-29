---
name: "DPC: Denoising Predictive Coding — End-to-End Generative World Models"
genre: "article"
url: "https://kdwonn.github.io/dpc/"
published: "2026-12-04"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130308922057929120"]
fetched_at: "2026-12-29T02:27:23.562591+00:00"
---

# DPC: Denoising Predictive Coding — End-to-End Generative World Models

## テーマ

- Denoising Predictive Coding（DPC）による、表現空間で将来を予測する確率的 world model の解説。著者らは、video denoiserをJEPAとして学習し、予測に必要な情報をencoderに学習させる手法を提示している。

## 著者の主張

- 記事の説明では、encoderが各フレームをlatentに変換し、denoiserが過去のclean latentから将来latentを予測する。学習時にはnoisy target側のlatentへの勾配をstop-gradientし、cleanなcontext側を通じてencoderを更新する。記事は、この構成がtarget latentを情報の少ない表現にして予測を容易にする経路を遮り、将来予測に役立つ表現を学習させると説明している。手順はページ内に示されているが、ここでは独立した再現・実機検証を行っていない。

## 裏取り・注意点

- ページ内の実ロボット結果は著者らが掲載した評価で、Franka FR3の5課題・計50試行で41成功（課題別10/10、10/10、9/10、5/10、7/10）。独立実測とは区別する。公式リポジトリREADMEではコードとtraining recipesの公開、Python 3.12とuv、CUDA/GPU別の環境条件、外部DINOv3重みの必要性を確認できる。記事に示された性能や手法の有効性は著者の報告であり、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [プロジェクトページ（手法・勾配経路）](https://kdwonn.github.io/dpc/) · [arXiv論文（公開日）](https://arxiv.org/abs/2612.07941) · [公式GitHub README（環境・コード）](https://github.com/kdwonn/DPC)

## 変更履歴

- 2026-12-29: 初回登録
