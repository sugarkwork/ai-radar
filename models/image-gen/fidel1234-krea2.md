---
name: "Krea2 Asian Character LoRA"
genre: "image-gen"
url: "https://huggingface.co/fidel1234/Krea2"
model: "fidel1234/Krea2"
license: "mit"
downloads: 1124276
likes: 75
created: "2026-09-21"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "ベースモデル利用時はKrea 2 Community License AgreementとAcceptable Use Policyにも従う必要があるとモデルカードに記載。個別LoRAの実用性・再現性は独立確認していない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124078416991551896"]
fetched_at: "2026-12-26T11:15:27.306312+00:00"
---

# Krea2 Asian Character LoRA

## 出来ること

- Krea 2 RawおよびTurbo向けとして説明されているLoRA。モデルカードは、主にアジア系、特に日本人を題材に学習したと記載している。推奨ウェイトは0.8〜1.0、推論ステップは20〜30。これらは配布者の説明であり、独立実測ではない。

## 目的・背景

- 配布者は、人物の寄り・中距離・全身や異なる角度を含むデータセットで学習し、構図や視点を扱いやすくする意図を説明している。学習方法・データの品質や効果は独立確認していない。

## 収録ファイル

- モデルカードによると、各.safetensorsファイルに対応する同名のPNGプレビュー画像があり、生成ワークフローとトリガーワードはPNG画像のメタデータに格納されている。ワークフロー情報がモデルファイル自体に埋め込まれているわけではない。

## 実行条件

- Diffusers例では、diffusers、transformers、accelerateをインストールし、ベースモデルkrea/Krea-2-Rawを読み込んでから本LoRAを適用する。例はCUDAとbfloat16を指定し、Apple端末ではmpsへ切り替えるコメントがある。必要VRAMや全環境での動作はモデルカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- DiffusersではベースモデルをDiffusionPipeline.from_pretrainedで読み込み、pipe.load_lora_weights("fidel1234/Krea2")でLoRAを適用する。ComfyUI等では、対応するPNGプレビューを読み込んで埋め込みワークフロー、パラメータ、トリガーワードを確認または利用する方法がモデルカードに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
