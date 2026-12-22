---
name: "Noct Q: Qwen Image 2.1 Uncensored Realism"
genre: "image-gen"
url: "https://huggingface.co/Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1"
model: "Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1"
license: "other"
downloads: 265422
likes: 857
created: "2026-09-28"
updated: "2026-09-30"
flags: ["unverified"]
risk_notes: "成人向け・写実的な生成性能やLoRA不要という説明は配布者の主張で、独立した動作・品質検証は確認していない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134327650084618593"]
fetched_at: "2026-12-21T17:50:44Z"
---

# Noct Q: Qwen Image 2.1 Uncensored Realism

## 出来ること

- Qwen Image 2.1を基にした画像生成モデル。モデルカードでは、成人ヌード・露骨なシーンをLoRAなしで生成できること、写実的な写真表現、文字描画、アニメ・絵画風を特徴として挙げている。これらは配布者の説明であり、独立した性能確認ではない。

## 目的・背景

- 配布者は、Qwen Image 2.1のTransformer重みを変更した派生モデルと説明している。通常のQwen Image 2.1公式資料は画像生成と画像編集を説明しているが、この派生版の成人向け性能は公式基盤モデル資料で裏付けられていない。

## 収録ファイル

- モデルカードにはV4 INT8重み `NoctQ_V4_int8_convrot.safetensors`（7.3 GB）、旧版V3 INT8重み、および `NoctQ_V4_workflow.json` が掲載されている。重みの配置先はComfyUIの `models/diffusion_models` とされる。テキストエンコーダー `qwen3vl_8b_int8_convrot.safetensors` とVAE `qwen_image_2.1_vae_bf16.safetensors` は別途必要と記載。

## 実行条件

- 配布者の記載ではV4 INT8は8〜12 GBのGPUメモリ、ComfyUI 0.37以降、標準ノードのみを想定。ライセンス欄およびLICENSE/NOTICEではQwen Research License Agreementの下で非商用利用のみとしている。実際の動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の手順: V4 INT8重みをComfyUIの `models/diffusion_models` に置き、テキストエンコーダーを `models/text_encoders`、VAEを `models/vae` に置く。`NoctQ_V4_workflow.json` をComfyUIにドラッグしてワークフローを読み込む。モデルカードの推奨設定は25ステップ、Euler、simple、CFG 3（負のプロンプトを使用）。CFG 1では約2倍速くなる一方、負のプロンプトを無視すると説明されている。

## 変更履歴

- 2026-12-22: 初回登録
