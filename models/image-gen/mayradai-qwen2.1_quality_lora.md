---
name: "Quality LoRA and ID LoRA for Qwen-Image 2.1"
genre: "image-gen"
url: "https://huggingface.co/Mayradai/Qwen2.1_quality_lora"
model: "Mayradai/Qwen2.1_quality_lora"
license: "other"
downloads: 0
likes: 40
created: "2026-12-16"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "モデルカードの生成例と評価値は作者による限定的なテスト報告で、独立検証ではない。作者は非Turboモデルでの推論、他のステップ数、他のLoRAとの併用を未テストとしている。モデルカードはQwen Research Licenseに基づく研究・評価用途のみ、商用利用不可と記載。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/SlipperyGem/status/2133767594373235186"]
fetched_at: "2026-12-24T12:45:18.383961+00:00"
---

# Quality LoRA and ID LoRA for Qwen-Image 2.1

## 出来ること

- 配布されているQuality LoRAはテキストからの画像生成と一般的な画像編集向け、ID LoRAはQuality LoRAと併用する顔・頭部置換向け。作者はComfyUI用ワークフローと設定済みプロンプト例も掲載している。

## 目的・背景

- 作者は、自然な光や場面になじむ人物などを狙ったQuality LoRAと、入力写真の顔・頭部置換を補助するID LoRAとして説明している。これらの効果説明とテスト結果は作者の記述であり、独立に確認されたものではない。

## 収録ファイル

- モデルカードには `Q2.1_Quality_lora.safetensors`（117 MB、rank 32）と `Q2.1_id_lora.safetensors`（59 MB、rank 16）、および `workflows/Q2.1_edit_and_face_swap.json`、`workflows/Q2.1_text_to_image.json` が掲載されている。

## 実行条件

- 作者が記載した生成設定はComfyUI、Turboモデル `qwen_image_2.1_turbo_int8_convrot`、8 steps、Euler、CFG 1。ワークフローは組み込みノードのみを使い、`Text Encode Qwen Image 2.1` を含むComfyUIが必要とされる。Quality単体はテキスト生成・一般編集にstrength 1.0、顔・頭部置換ではQuality 1.0とID 0.6を使う設定例。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIに該当するJSONワークフローを読み込む。テキスト生成・一般編集ではQuality用ワークフローを使い、顔・頭部置換では編集・置換用ワークフローを使う。作者は置換時に `<image1>` を編集対象、`<image2>` を移植元とすること、Keep文に表情を含めること、ID LoRAをstrength 1.0にしないことを案内している。

## 変更履歴

- 2026-12-24: 初回登録
