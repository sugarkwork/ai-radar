---
name: "RMBG-3.0-Comfy"
genre: "image-gen"
url: "https://huggingface.co/briaai/RMBG-3.0-Comfy"
model: "briaai/RMBG-3.0-Comfy"
license: "cc-by-nc-4.0"
downloads: 188813
likes: 49
created: "2026-11-18"
updated: "2026-11-18"
flags: ["unverified"]
risk_notes: "配布リポジトリのREADMEにはComfyUIの版、必要ノード、具体的な実行手順、VRAM要件の記載がありません。元モデル公式カードにある32 GB以上というGPU要件は、ComfyUI用再梱包版の実行条件として確認できていません。配布リポジトリのライセンス表示はCC BY-NC 4.0です。元モデル公式カードは非商用利用向けと記載しています。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2124132252858916876"]
fetched_at: "2026-12-26T12:46:46Z"
---

# RMBG-3.0-Comfy

## 出来ること

- 背景除去向けRMBG 3.0のComfyUI用モデルファイルを配布します。元モデルの公式カードは、画像から被写体のアルファマットを生成するモデルと説明しています。

## 目的・背景

- 配布者のREADMEは、元モデルのファイルをComfyUIで使える形に再梱包したものと説明しています。

## 収録ファイル

- README記載の配置対象は、diffusion_models内のrmbg3_bf16.safetensorsとrmbg3_int8_convrot.safetensors、text_encoders内のqwen3vl_4b_bf16.safetensorsとqwen3vl_4b_int8_convrot.safetensors、vae内のflux2-vae.safetensorsです。

## 実行条件

- READMEはモデルファイルをComfyUI/models/diffusion_models、ComfyUI/models/text_encoders、ComfyUI/models/vaeへ配置するよう記載しています。ComfyUIの版、必要ノード、具体的な実行手順やハードウェア要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのフォルダツリーに従い、モデルファイルをComfyUI/models/diffusion_models、テキストエンコーダーをComfyUI/models/text_encoders、VAEをComfyUI/models/vaeへ配置します。READMEにはワークフローやノード操作の手順はありません。

## 変更履歴

- 2026-12-26: 初回登録
