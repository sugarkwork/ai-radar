---
name: "Kandinsky-ImageSR-2.0-ComfyUI"
genre: "image-gen"
url: "https://huggingface.co/NidAll/Kandinsky-ImageSR-2.0-ComfyUI"
model: "NidAll/Kandinsky-ImageSR-2.0-ComfyUI"
license: "mit"
downloads: 0
likes: 28
created: "2026-11-26"
updated: "2026-11-30"
flags: ["unverified"]
risk_notes: "INT8/W4A8の品質・速度やW4A8が4 GB VRAMに収まるという記述は配布者の説明で、独立した実測は確認していない。x1対応には対応版のComfyUI-Kandinsky-ImageSR2が必要とされる。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/realrebelai/status/2126073181001691550"]
fetched_at: "2026-12-31T12:15:01.029479+00:00"
---

# Kandinsky-ImageSR-2.0-ComfyUI

## 出来ること

- Kandinsky ImageSR 2.0のComfyUI用チェックポイント。モデルカードはx1のネイティブ解像度補正とx2・x4の拡大に対応すると説明している。

## 目的・背景

- 元のKandinsky ImageSR 2.0をComfyUI-Kandinsky-ImageSR2およびcomfy-kitchenで利用するため、単一ファイルのネイティブComfyUIチェックポイントとして変換したもの。配布者はBF16、INT8 ConvRot、W4A8の3種類を掲載している。

## 収録ファイル

- モデルカード掲載のファイルはINT8 ConvRot版 3.76 GB、W4A8版 2.15 GB、BF16版 7.41 GB。いずれもsafetensors形式。

## 実行条件

- ComfyUIとcomfy-kitchen 0.2.36以上、およびx1利用時はx1対応版のComfyUI-Kandinsky-ImageSR2が必要。チェックポイントをComfyUI/models/diffusion_models/へ、FLUX.1 VAE（ae.safetensorsまたはae-bf16.safetensors）をComfyUI/models/vae/へ配置する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI-Kandinsky-ImageSR2カスタムノードを導入し、選んだsafetensorsをComfyUI/models/diffusion_models/に置く。FLUX.1 VAEをmodels/vae/に配置し、「Kandinsky ImageSR 2.0 Model」と「Kandinsky ImageSR 2.0 Upscale」ノードで読み込む。INT8利用時はComfyUI標準のModel Attention Backendノードを任意で使えると配布者は説明している。

## 変更履歴

- 2026-12-31: 初回登録
