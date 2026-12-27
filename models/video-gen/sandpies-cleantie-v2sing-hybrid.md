---
name: "CleanTie v2Sing hybrid"
genre: "video-gen"
url: "https://huggingface.co/sandpies/cleantie-v2Sing-hybrid"
model: "sandpies/cleantie-v2Sing-hybrid"
license: "other"
downloads: 99125
likes: 58
created: "2026-11-22"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "量子化精度や映像・音声の品質に関する数値は配布者のモデルカード記載で、独立した実測としては確認していない。配布者記載のライセンスはMiniMax H3 Community License Agreement。利用条件の詳細は当該ライセンス本文で確認が必要。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/toyxyz3/status/2124930830770504017"]
fetched_at: "2026-12-27T15:41:45Z"
---

# CleanTie v2Sing hybrid

## 出来ること

- 配布者は、MiniMax-H3 Ref2VA系の音声付き動画生成向けチェックポイントとして説明している。モデルカードには8ステップ設定やComfyUIでの利用方法が記載されている。

## 目的・背景

- 配布者は、CleanTieを含むMiniMax-H3 Ref2VA系チェックポイントをまとめ、複数の量子化版を提供している。量子化品質や生成品質に関する記述は配布者の説明であり、独立評価ではない。

## 収録ファイル

- モデルカードのV1 CleanTie欄には、INT8 MinMaxxed、W6 g16 HQ、W4W6 Compact、BF16の.safetensorsファイルが掲載されている。

## 実行条件

- モデルカードはComfyUIの `ComfyUI/models/diffusion_models/` への配置を案内し、推奨値として8 steps、`lcm` または `dpmpp_2m` sampler、`beta_57` scheduler、MiniMax H3用のtext encoderとvideo/audio VAEを記載している。必要VRAMは選択するモデルファイルや構成に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順に従い、選んだ `.safetensors` を `ComfyUI/models/diffusion_models/` に置く。ComfyUIで `Load Diffusion Model`（`UNETLoader`）を使い、8 stepsに設定する。scheduler等の設定例はモデルカードを参照。

## 変更履歴

- 2026-12-27: 初回登録
