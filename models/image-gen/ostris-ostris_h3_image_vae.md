---
name: "Ostris H3 Image VAE"
genre: "image-gen"
url: "https://huggingface.co/ostris/ostris_h3_image_vae"
model: "ostris/ostris_h3_image_vae"
license: "other"
downloads: 146096
likes: 114
created: "2026-11-25"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "ライセンスはMiniMax-H3-Image Community License Agreement。利用地域などの条件を含むため、利用前に配布元およびベースモデルのライセンス全文を確認してください。"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/ostrisai/status/2125689235558760633"]
fetched_at: "2026-12-29T02:55:16.810427+00:00"
---

# Ostris H3 Image VAE

## 出来ること

- MiniMax-H3-ImageのVAE decoderを微調整した重み。作者は、過度にシャープな細部をなめらかにし、小さな文字や顔の品質を改善すると説明している。この効果は配布元の説明であり、ここでは独立に検証していない。

## 目的・背景

- 作者の投稿によると、公式VAEの代替として使えるdecoder-only fine-tuneとして公開された。配布元カードもencoderは変更しておらず、MiniMax-H3-ImageのVAE componentに差し替えられるとしている。

## 収録ファイル

- 配布元カードによると、ComfyUI用に`ostris_h3_image_vae_fp16.safetensors`、Diffusers用にルートの`config.json`と`diffusion_pytorch_model.safetensors`（fp16）がある。

## 実行条件

- ComfyUIでは重みを`ComfyUI/models/vae/`に置き、標準のMiniMax-H3-Image VAEの代わりに選択する。Diffusersでは`AutoencoderKLMiniMaxH3Image`がdiffusersの`main`にのみあるとカードに記載され、GitHubからのインストール例が示されている。カードのDiffusers例はCUDA device mapとCPU offloadを使用する。具体的なGPU最低要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは配布元カードの指定ファイルをVAEフォルダに配置して選択する。DiffusersではMiniMax-H3-Imageのpipelineを読み込み、`AutoencoderKLMiniMaxH3Image.from_pretrained("ostris/ostris_h3_image_vae", ...)`でVAEをロードして`pipe.update_components(vae=vae)`で差し替える。詳細は配布元カードのコード例を参照。

## 変更履歴

- 2026-12-29: 初回登録
