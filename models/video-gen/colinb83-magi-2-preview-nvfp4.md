---
name: "MAGI-2-preview-NVFP4"
genre: "video-gen"
url: "https://huggingface.co/colinb83/MAGI-2-preview-NVFP4"
model: "colinb83/MAGI-2-preview-NVFP4"
license: "apache-2.0"
downloads: 183491
likes: 94
created: "2026-11-26"
updated: "2026-11-28"
flags: ["unverified"]
risk_notes: "性能値と画質比較は配布者のREADME記載で、独立検証ではありません。記載の測定条件はRTX PRO 6000 Blackwell等に限られ、他の構成での動作・速度・画質は未確認です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/LUMOSNET/status/2126770516119986621"]
fetched_at: "2026-12-15T08:26:50.975695+00:00"
---

# MAGI-2-preview-NVFP4

## 出来ること

- MAGI-2-previewの動画生成モデルをNVFP4形式の重みで利用できます。READMEによるとComfyUI用ファイルがあり、テキストからの動画生成、画像を使った動画生成、音声・動画の個別ガイダンスに対応するワークフローがノードパック側に用意されています。モデル作者はRTX PRO 6000 Blackwellでの生成時間を報告していますが、独立した検証ではありません。

## 目的・背景

- 元のMAGI-2-previewの重みのうちMixture-of-Experts専門家重みをNVFP4に量子化し、その他のTransformer重みはbf16のまま収録したモデルです。READMEではNVFP4を保存形式と説明し、対応ローダーが実行時に専門家重みをbf16へ復元するとしています。量子化ファイルは元の228.1 GBから71.8 GBになっています。

## 収録ファイル

- README記載では、`preview/`に39個のSafetensorsシャード（計71.83 GB）とインデックス、量子化マニフェストがあります。ComfyUI向けには`comfyui/diffusion_models/magi2_preview_nvfp4_comfy.safetensors`（71.8 GB）、1080p用のrefiner（13.5 GB）、Wan2.2 VAE（2.8 GB）があります。テキストエンコーダーと音声VAEは含まれず、元のSand AIリポジトリから別途取得する必要があるとREADMEに記載されています。

## 実行条件

- 作者READMEのComfyUI手順では`comfyui-magi2-native`ノードパックが必要です。作者記載の条件は96 GB GPU 1基と空きホストRAM約64 GBで、モデル全体をGPUに載せ、部分的なオフロードには対応しません。測定はRTX PRO 6000 Blackwell上で実施したと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEに記載の手順概要：1) `comfyui-magi2-native`をComfyUIの`custom_nodes/`へ配置し、リポジトリ記載のワークフローを開く。2) Hugging Face CLIでこのリポジトリの`comfyui/*`を取得し、`comfyui/diffusion_models/*`と`comfyui/vae/*`をComfyUIの対応する`models/`フォルダへ移す。3) Sand AIの元リポジトリから`text_encoder/*`と`stable-audio-open-1.0/*`を取得して、ComfyUIの`models/magi2`へ置く。4) ワークフローを読み込み、モデルとWan VAEを選ぶ。1080pにはrefinerも必要です。詳細は[モデルREADME](https://huggingface.co/colinb83/MAGI-2-preview-NVFP4/blob/main/README.md)と[ノードパックREADME](https://github.com/Colnb83/comfyui-magi2-native)を参照してください。

## 変更履歴

- 2026-12-15: 初回登録
