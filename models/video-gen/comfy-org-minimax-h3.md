---
name: "MiniMax H3 (ComfyUI向け再パッケージ)"
genre: "video-gen"
url: "https://huggingface.co/Comfy-Org/MiniMax-H3"
model: "Comfy-Org/MiniMax-H3"
license: "other"
downloads: 38543267
likes: 2896
created: "2026-07-30"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "配布ページのライセンス表示は minimax-h3-community-license-agreement。READMEはMiniMaxAIのライセンスへのリンクを示すが、ここではライセンス本文を確認できていないため、利用条件の詳細は要確認。README記載の設定・推奨条件は作者側の説明で、独立した実行検証は行っていない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2137041171864244619"]
fetched_at: "2026-12-27T06:33:45.458344+00:00"
---

# MiniMax H3 (ComfyUI向け再パッケージ)

## 出来ること

- ComfyUI向けに再パッケージされたMiniMax H3関連ファイルを配布。READMEにはテキスト・画像・参照画像からの画像／動画生成などのワークフローが掲載されている。

## 目的・背景

- READMEによると、元の配布元など複数のリポジトリに由来するモデルファイルをComfyUIで利用できる形にまとめている。

## 収録ファイル

- README記載の一覧には、diffusion_models、text_encoders、loras、vae、model_patches、latent_upscale_models、embeddings用のファイルがある。

## 実行条件

- READMEは、diffusion modelではPyTorch cu130を利用できる場合にint8_convrotを推奨し、fp8_scaledはint8_convrotを使えない場合に限るよう説明している。また、nvfp4 text encoderはBlackwell GPUを必要としないとの記載がある。詳細なハードウェア要件はREADMEに示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの指定に従い、モデルをComfyUI/models/以下の用途別フォルダ（diffusion_models、text_encoders、loras、vae等）へ配置する。埋め込みはCLIPTextEncodeのプロンプト内で `embedding:` に続けてファイル名を指定する。READMEから各ワークフローへリンクされている。

## 変更履歴

- 2026-12-27: 初回登録
