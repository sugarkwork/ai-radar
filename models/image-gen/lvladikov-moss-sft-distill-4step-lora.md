---
name: "MOSS-SFT-Distill-4step-LoRA"
genre: "image-gen"
url: "https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA"
model: "lvladikov/MOSS-SFT-Distill-4step-LoRA"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "作者の速度・画質比較は Comfy Cloud 上の報告で、独立検証は未実施。MOSS-Image SFT 専用。Diffusers のカスタムパイプラインではリモートコードの確認が必要。追加の編集用 LoRA や PiD は別ライセンス。"
downloads: 25866
likes: 90
created: "2026-11-19"
updated: "2026-12-04"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123561525927649280"]
fetched_at: "2026-12-25T06:47:21Z"
---

# MOSS-SFT-Distill-4step-LoRA

## 出来ること

- MOSS-Image SFT の画像生成を4ステップ、CFG 1で行うための蒸留 LoRA。作者によれば、50ステップ・CFG 3の教師モデルの100回に対し、モデル呼び出しは4回。テキスト画像生成、レイアウト指定、画像編集などの ComfyUI ワークフローも配布。作者は22画像の Comfy Cloud 実行で GPU 時間26.6秒対387.3秒と報告している。

## 目的・背景

- 50ステップの教師モデルに対する分布マッチングと、実写真および教師画像を利用する識別器で学習した LoRA。作者によると公開チェックポイントは6万サンプル、rank 64、252モジュール。OpenMOSS の公式製品ではない。

## 収録ファイル

- 通常版 moss_sft_4step_rank_64_lora.safetensors と ComfyUI 用 moss_sft_4step_rank_64_lora_comfyui.safetensors、ローカル・クラウド用ワークフロー10件、チェックポイント情報、LICENSE、NOTICE.txt。作者によれば ComfyUI 版は alpha 値を調整している。

## 実行条件

- ベースモデルは OpenMOSS-Team/MOSS-Image-SFT。作者の Diffusers 手順は Python 3.10以上、CUDA 対応 PyTorch 2.9以上を案内。diffusers>=0.38、transformers>=5.3、accelerate>=1.10、safetensors>=0.6、Pillow>=10 を使用。ComfyUI は MOSS-Image 対応版とベースモデル、テキストエンコーダー、VAE が必要。Mac では大画像の VAE デコードに制約があり、Tiled VAE または CPU VAE が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI の models/loras に _comfyui 版を配置し、配布の t2i ワークフローを読み込む。LoRA 強度1.0、CFG 1、Euler、Manual Sigmas に 1.0, 0.91, 0.717, 0.024, 0.0 を設定。Diffusers では通常版を使い、モデルカードの未マージ適用ヘルパーを参照。num_inference_steps=4、guidance_scale=1.0 を指定する。

## 変更履歴

- 2026-12-25: 初回登録
