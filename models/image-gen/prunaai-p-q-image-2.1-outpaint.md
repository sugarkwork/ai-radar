---
name: "P-Q-Image-2.1-Outpaint"
genre: "image-gen"
url: "https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint"
model: "PrunaAI/P-Q-Image-2.1-Outpaint"
license: "other"
flags: ["unverified"]
risk_notes: "投稿はComfyUI workflow readyと述べるが、確認したモデルカードの手順はDiffusers向けで、表示された配布ファイル一覧にもComfyUIワークフローは見当たらない。ComfyUIでの利用手順・対応状況は未確認。モデルカード記載の保持領域の画素差などは配布者による20枚・各1 seedの評価で、独立実測ではない。"
downloads: 499
likes: 15
created: "2026-12-22"
updated: "2026-12-22"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NO8D_2026/status/2135552230958715198"]
fetched_at: "2026-12-24T12:16:53Z"
---

# P-Q-Image-2.1-Outpaint

## 出来ること

- 写真を大きなキャンバス上に配置し、生成したい部分をフラットグレー (128, 128, 128) にすると、グレー領域を周囲のシーンに続く画像で補完するoutpainting用LoRA。モデルカードは、元写真を配置したまま保持しグレー部分を埋める用途と説明している。6-step、8-step、Turbo用8-step、base用40-stepのバリアントがある。

## 目的・背景

- 配布者によると、Qwen-Image-2.1や蒸留版にグレー付きキャンバスを渡すだけでは画像全体が再構成され、元写真の位置や大きさが変わることがあるため、元写真を維持して外側を生成するLoRAを用意した。モデルカード掲載の比較は20枚を各1 seedで評価したもの。

## 収録ファイル

- モデルカードにはLoRAの重み4種が掲載されている: p_q_image_2.1_outpaint_6_steps_v0.2.safetensors、p_q_image_2.1_outpaint_8_steps_v0.2.safetensors、p_q_image_2.1_outpaint_base_v0.1.safetensors、p_q_image_2.1_outpaint_turbo_v0.2.safetensors。別途LICENSE、NOTICE、README.md、assets、examplesもファイル一覧に表示される。

## 実行条件

- モデルカードのQuickstartはCUDA GPUを必要とすると記載。PyTorch、torchvision、Diffusers、Transformers、Hugging Face Hub、Accelerate、PEFT、Pillow、NumPyを指定している。6/8-step版はベースモデルQwen/Qwen-Image-2.1と対応するPrunaAI/P-Q-Image-2.1蒸留LoRAが必要。Turbo版はQwen/Qwen-Image-2.1-Turboを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusers用Quickstartでは、対象バリアントのLoRAと必要な蒸留LoRAをロードし、元写真をキャンバスに貼って周囲をRGB (128, 128, 128) で塗る。指示文は「Outpaint the image: replace the solid gray areas with a seamless continuation of the scene, keeping the existing picture unchanged.」。任意でシーン説明を追記できる。6-stepは画像サイズに応じたsigma shiftを使い、8-step/Turboは指定sigmaをそのまま使う。キャンバスの辺は32の倍数に丸められ、モデルカードはリサイズを避ける場合は両辺を32の倍数にするよう案内している。

## 変更履歴

- 2026-12-24: 初回登録
