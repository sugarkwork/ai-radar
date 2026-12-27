---
name: "Anima"
genre: "image-gen"
url: "https://huggingface.co/circlestone-labs/Anima"
model: "circlestone-labs/Anima"
license: "other"
downloads: 3165085
likes: 2818
created: "2026-01-29"
updated: "2026-12-02"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2131370877489185267"]
fetched_at: "2026-12-27T18:03:31+00:00"
---

# Anima

## 出来ること

- アニメ・イラストを中心とした非写実的な画像を生成する2Bパラメータのテキスト画像モデル。公式カードは写実表現を得意としないと説明している。

## 目的・背景

- CircleStone LabsとComfy Orgの共同開発。公式カードによると、アニメ画像数百万点と非アニメの芸術画像約80万点で学習し、合成データは使用していない。

## 収録ファイル

- モデルカードはAnima-Base、Anima-Aesthetic、Anima-Turboの各版を案内。ComfyUI用に anima-base-v1.0.safetensors、qwen_3_06b_base.safetensors、qwen_image_vae.safetensors をそれぞれ diffusion_models、text_encoders、vae に配置する手順を掲載。

## 実行条件

- 公式カード記載のComfyUIネイティブ対応。推奨解像度は512²〜1536²、通常版は30〜50 steps・CFG 4〜5。Turbo版はCFG 1・8〜12 steps。必要VRAMや対応OSの具体的条件はカードに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- タグは小文字にし、アンダースコアの代わりに空白を使う（scoreタグを除く）。タグと自然文は混在でき、自然文だけなら詳しく記述し、2文以上を目安にするよう公式カードが案内。カードには推奨のpositive/negative prefix、タグ順、ComfyUIワークフローへのリンクもある。

## 変更履歴

- 2026-12-27: 初回登録
