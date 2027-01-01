---
name: "Kandinsky-SR-ComfyUI"
genre: "video-gen"
url: "https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI"
model: "PedroMarinhoDev/Kandinsky-SR-ComfyUI"
license: "mit"
downloads: 0
likes: 120
created: "2026-11-26"
updated: "2026-11-26"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2126136754709434833"]
fetched_at: "2027-01-01T11:01:29.833476+00:00"
---

# Kandinsky-SR-ComfyUI

## 出来ること

- Kandinsky ImageSR 2.0による画像の2倍・4倍化と、Kandinsky 6.0 Video SR 2.0による動画の2倍・2.25倍・4倍化に使うComfyUI用モデル重みを配布。bf16版とint8 ConvRot版がある。

## 目的・背景

- Kandinskyの画像・動画超解像モデルをComfyUIのネイティブノードで利用するため、重みをComfyUI向けの単一safetensors形式にまとめた配布物。配布者は元の重みを再パッケージし、int8 ConvRot版は量子化したと説明している。

## 収録ファイル

- 動画用transformer（bf16またはint8 ConvRot）、KVAE 3D、倍率に対応するlatent upscaler、画像用transformer（bf16またはint8 ConvRot）。画像用には別途FLUX.1 VAEのae.safetensorsが必要。配布ページに各ファイルのサイズと配置先が記載されている。

## 実行条件

- ComfyUIと対応するKandinsky SRノードが必要。配布READMEではComfyUI Manager、Comfy CLI、またはGit cloneでノードを導入し、Hugging Face CLIでモデルを取得する手順を案内。fastカーネルはTritonを使い、RTX 30シリーズ以降のNVIDIA GPUが必要。fastが使えない場合も通常経路で動くが、特に動画処理は大幅に遅くなると配布者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI/custom_nodesへノードを導入して再起動し、ComfyUI/modelsで`hf download PedroMarinhoDev/Kandinsky-SR-ComfyUI --local-dir . --include "*.safetensors"`を実行。ノードリポジトリの`example_workflows/kandinsky_video_sr.json`または`kandinsky_image_sr.json`を開く。画像用はtransformerとFLUX.1 VAE、動画用はtransformer、KVAE、倍率に合うupscalerを用意する。

## 変更履歴

- 2027-01-01: 初回登録
