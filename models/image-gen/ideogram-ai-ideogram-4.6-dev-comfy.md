---
name: "Ideogram 4.6 dev for ComfyUI"
genre: "image-gen"
url: "https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy"
license: "other"
flags: ["unverified"]
risk_notes: "Hugging Face上でファイルにアクセスするには条件への同意が必要。モデルカードにはComfyUIの最低バージョンが記載されていないため、投稿記載の0.48以上という要件はこの一次資料では確認できていない。"
model: "ideogram-ai/Ideogram-4.6-dev-Comfy"
downloads: 599057
likes: 1844
created: "2026-12-07"
updated: "2026-12-09"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131870318310609352"]
fetched_at: "2026-12-27T08:09:21.221948+00:00"
---

# Ideogram 4.6 dev for ComfyUI

## 出来ること

- Ideogram 4.6 devのComfyUI向けモデルファイル一式。公式カードはテキストからの画像生成と画像編集を案内し、Magic Prompt LoRAで短いプロンプトを詳細なJSONキャプションに展開する方法を説明している。これらは公式カードの説明であり、ここでは独立した実機検証を示さない。

## 目的・背景

- Ideogram 4.6 devのモデルファイルをComfyUIで利用できるよう再構成した配布。モデルカードから、元モデルのカード・ベンチマーク・プロンプトガイドと、公式コード・ドキュメントへのリンクをたどれる。

## 収録ファイル

- モデルカードに記載された配置先は diffusion_models（bf16版・int8_convrot版）、text_encoders（qwen3vl_8bのbf16版・int8_convrot版）、loras（Magic Prompt LoRA）、vae（flux2-vae）。ファイルへのアクセスにはHugging Face上で条件への同意が必要。

## 実行条件

- ComfyUIで利用するモデル構成が案内されている。カードには最低ComfyUIバージョン、必要VRAM、OSの指定は見当たらない。投稿はComfyUI 0.48以上が必要と述べているが、カードでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カードの説明では、Magic Prompt LoRAをqwen3vl_8bテキストエンコーダーにLoad LoRAノードで適用し、Ideogram 4.6 Magic Promptノードと組み合わせる。画像編集では参照画像も同ノードへ接続し、出力されたキャプションをLoRAなしのqwen3vl_8bでエンコードする。モデルファイルはカード記載のComfyUI/models配下の各フォルダーに配置する。

## 変更履歴

- 2026-12-27: 初回登録
