---
name: "Qwen-Image-2.1 Text Encoder (Heretic) — GGUF · FP8 · bf16"
genre: "image-gen"
url: "https://huggingface.co/pottokao/Qwen-Image-2.1-Text-Encoder-Heretic-GGUF"
model: "pottokao/Qwen-Image-2.1-Text-Encoder-Heretic-GGUF"
license: "apache-2.0"
downloads: 82092
likes: 376
created: "2026-09-20"
updated: "2026-09-24"
flags: ["unverified"]
risk_notes: "「拒否率95%減」「通常プロンプトで品質低下なし」「参照画像最大10枚」「透過画像生成」は投稿本文の主張。確認したモデルカードには拒否率の測定値（5/100）とbf16版での別スクリプト再確認（0/20）が記載されているが、独立検証ではない。投稿の品質・参照枚数・透過生成の各主張を独立には確認していない。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/0xSWYAM/status/2138163388119486686"]
fetched_at: "2026-12-30T08:30:40.708027+00:00"
---

# Qwen-Image-2.1 Text Encoder (Heretic) — GGUF · FP8 · bf16

## 出来ること

- Qwen-Image-2.1のテキストエンコーダー差し替え用モデル。作者は拒否動作を抑える目的でHeretic directional ablationを適用したと説明している。GGUF版はComfyUI-GGUFと追加ノードを使う構成で利用でき、Q4_K_M、Q6_K、Q8_0を収録。

## 目的・背景

- 作者の説明では、Qwen-Image-2.1が使うQwen3-VL-8B-Instruct由来のテキストエンコーダーに対し、拒否動作を除く方向性アブレーションを施したコミュニティ派生モデル。Alibaba/Qwenとは非提携・非公認と明記されている。

## 収録ファイル

- GGUF: qwen3vl_8b_heretic-Q4_K_M.gguf（5.03 GB）、Q6_K（6.88 GB）、Q8_0（8.71 GB）。別途、vision tower用mmproj-qwen3vl_8b_heretic-f16.gguf（1.16 GB）が必要。Safetensors版はFP8（9.34 GB）とbf16（17.53 GB）。

## 実行条件

- ComfyUIでGGUFを使う場合、city96/ComfyUI-GGUFとpottokao-dotcom/ComfyUI-GGUF-Qwen3VL-TEが必要。mmprojをGGUFと同じフォルダーに置き、ComfyUI/models/text_encoders/に両ファイルを配置する。モデルカードに記載された検証環境はComfyUI 0.36.0、ComfyUI-GGUFの指定コミット、NVIDIA GPU。Macでは未テストと作者が記載。ライセンス表示はApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: 1) 2つのカスタムノードをComfyUI/custom_nodes/に導入。2) GGUFとmmprojをComfyUI/models/text_encoders/に置き、ファイル名を変更しない。3) ComfyUIを再起動し、CLIPLoaderGGUFでtype=qwen_imageを選び、TextEncodeQwenImage21へ接続する。サンプラー設定例は25 stepsで、文字を含む画像ではKSamplerAdvancedを2段接続し、前半cfg 1.0、後半cfg 3.0とする。これらはモデルカードに記載された手順・推奨値。

## 変更履歴

- 2026-12-30: 初回登録
