---
name: "Wan2.2-TI2V-5B"
genre: "video-gen"
url: "https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B"
model: "Wan-AI/Wan2.2-TI2V-5B"
license: "apache-2.0"
downloads: 22958
likes: 1280
created: "2025-07-18"
updated: "2025-08-07"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-23T15:18:49Z"
---

# Wan2.2-TI2V-5B

## 出来ること

- 公式モデルカードによると、テキストからの動画生成と画像からの動画生成に対応し、720p・24fpsの出力をサポートします。単一のコンシューマー向けGPUで動作可能と説明されています。GPU性能の比較や「高速」といった評価は作者側の説明であり、ここでは独立に検証していません。

## 目的・背景

- Wan2.2のTI2V-5Bモデル。公式カードは、高圧縮のWan2.2-VAEを使ったテキスト・画像入力対応モデルとして説明しています。

## 収録ファイル

- Hugging Face上のモデルリポジトリに、モデル重み、Wan2.2_VAE.pth、T5エンコーダー重み、設定ファイルなどが掲載されています。

## 実行条件

- 公式手順ではPyTorch 2.4.0以上とrequirements.txtの依存関係を案内しています。単一GPUの例は少なくとも24GB VRAM（RTX 4090を例示）で実行可能と記載され、オフロード、モデル型変換、T5のCPU実行オプションを使用します。実機での再現確認はしていません。

対応言語: 動画生成のプロンプト入力言語は、確認した公式モデルカードでは明記を確認できず不明。（出典: https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順の概要：Wan-Video/Wan2.2リポジトリをcloneし、PyTorch 2.4.0以上を用意してpip install -r requirements.txtを実行。huggingface-cli download Wan-AI/Wan2.2-TI2V-5B --local-dir ./Wan2.2-TI2V-5Bで重みを取得します。テキスト動画生成例は python generate.py --task ti2v-5B --size 1280*704 --ckpt_dir ./Wan2.2-TI2V-5B --offload_model True --convert_model_dtype --t5_cpu --prompt "..."。画像入力時は --image examples/i2v_input.JPG を加えると画像からの動画生成になります。

## 変更履歴

- 2026-12-23: 初回登録
