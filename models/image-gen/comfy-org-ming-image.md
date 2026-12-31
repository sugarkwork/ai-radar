---
name: "Ming-Image (Comfy-Org)"
genre: "image-gen"
url: "https://huggingface.co/Comfy-Org/Ming-Image"
model: "Comfy-Org/Ming-Image"
license: "mit"
downloads: 752340
likes: 138
created: "2026-09-24"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "モデルカードの「Original model repository」とワークフロー欄は0.1を案内しており、0.2ファイルの対応ワークフローや実行条件はこの配布ページでは確認できない。元モデルの推奨設定・80 GiB VRAM検証条件はinclusionAIの0.2 Design資料に基づくもので、この再梱包版やINT8版での実機動作確認を示すものではない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2126077366476898385"]
fetched_at: "2026-12-31T17:22:58Z"
---

# Ming-Image (Comfy-Org)

## 出来ること

- ComfyUI向けに再梱包されたMing-Imageのモデルファイルを利用できます。収録ファイル名には0.2 DesignのBF16とINT8の拡散モデルが含まれています。元モデルの公式説明では、0.2 Designは画像生成向けで、広告ビジュアルやUIデザイン案などを用途として挙げています。

## 目的・背景

- ComfyUIで扱えるよう、モデルファイルを所定のフォルダへ配置する形式で配布されています。配布ページは元モデルとして0.1系のリポジトリを列挙していますが、収録ファイル一覧には0.2 Designのファイルもあります。

## 収録ファイル

- モデルカードに、`models/diffusion_models/`用の`ming_image_0.2_design_bf16.safetensors`と`ming_image_0.2_design_int8_convrot.safetensors`が記載されています。`models/text_encoders/`には0.2用INT8テキストエンコーダーが記載され、VAEファイルも案内されています。

## 実行条件

- Comfy-Orgの配布ページはこの再梱包版の必要VRAMや0.2用ワークフロー条件を明記していません。元のinclusionAI 0.2 DesignモデルカードはBF16、CUDA GPU 1基、VRAM 80 GiBを検証済み構成として推奨し、標準サイズ2048×2048、12 sampling steps、CFG 1.0を案内しています。これらはINT8版の実行条件を保証する記述ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのフォルダ案内に従い、拡散モデルを`ComfyUI/models/diffusion_models/`、テキストエンコーダーを`ComfyUI/models/text_encoders/`、VAEを`ComfyUI/models/vae/`へ配置します。カード上のワークフロー例は0.1系です。0.2向けワークフローやINT8版の具体的な設定は、この配布ページでは確認できません。

## 変更履歴

- 2026-12-31: 初回登録
