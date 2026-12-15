---
name: "MiniMax H3 Image（Comfy-Org再パッケージ）"
genre: "image-gen"
url: "https://huggingface.co/Comfy-Org/MiniMax-H3-Image"
model: "Comfy-Org/MiniMax-H3-Image"
license: "other"
flags: ["unverified"]
risk_notes: "Comfy-Org版READMEはComfyUIへのファイル配置先を示すが、必要なComfyUIのバージョン、ハードウェア要件、実行手順全体は明記していない。独立した動作確認は未実施。利用前にライセンス条件を確認すること。年間売上が100万米ドルを超える場合、または第三者向けホステッドサービスを提供する場合は、MiniMaxの事前の書面許可が必要と記載されている。"
downloads: 5901082
likes: 584
created: "2026-11-08"
updated: "2026-12-09"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/toyxyz3/status/2120231094083813592"]
fetched_at: "2026-12-15T08:16:12Z"
---

# MiniMax H3 Image（Comfy-Org再パッケージ）

## 出来ること

- ComfyUI向けのMiniMax H3 Imageモデルファイル一式。モデルカードはText-to-Imageモデルとして分類し、Image Edit、Text to Image、Character Swapのワークフローを掲載している。

## 目的・背景

- ComfyUIで利用できるようにモデルファイルを再パッケージした配布物。元モデルの配布先としてMiniMaxAI/MiniMax-H3-Imageを記載している。

## 収録ファイル

- モデルカードに記載された配置先は、ComfyUI/models/diffusion_models/（bf16、int8_convrot、nvfp4、w4a8の拡散モデル）、ComfyUI/models/text_encoders/（Qwen系テキストエンコーダー）、ComfyUI/models/vae/（minimax_h3_image_vae_fp16.safetensors）。各ファイルの取得元や個別の必要性はワークフローごとに確認すること。

## 実行条件

- ComfyUI向けのモデルとして配布されている。必要なComfyUIのバージョン、ハードウェア要件、VRAM、OSは配布ページに明記されていない。ライセンスはminimax-h3-image-community-license-agreementで、年間売上が100万米ドルを超える場合、または第三者向けホステッドサービスを提供する場合にMiniMaxの事前書面許可が必要とモデルカードに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元は各モデルファイルをComfyUI/models/diffusion_models/、ComfyUI/models/text_encoders/、ComfyUI/models/vae/の該当フォルダーに置くよう案内している。プロンプト拡張にはGenerate Textノードとqwen3.8_27b_minimax_h3_image_pe_w4a8_gptq.safetensorsを推奨している。Text to Image、Image Edit、Character Swapのワークフローも掲載。

## 変更履歴

- 2026-12-15: 初回登録
