---
name: "LTX-2.5 Stage 1 2-Step Distillation LoRA"
genre: "video-gen"
url: "https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA"
model: "lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA"
license: "other"
downloads: 2992
likes: 18
created: "2026-11-09"
updated: "2026-11-16"
flags: ["unverified"]
risk_notes: "配布者は実験的で本番動画向けではなく、素早いプレビュー向けと説明している。2ステップ生成の品質・速度は独立検証していない。Diffusersの掲載例はLTX-2.5を読み込みLoRAを適用して動画を書き出すが、モデルカードの標準引数例自体ではステップ数や第2段の構成を指定していない。掲載されたComfyUIワークフローの動作条件は各ワークフロー記載に依存する。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2121365740393570812"]
fetched_at: "2026-12-15T07:04:49.805530+00:00"
---

# LTX-2.5 Stage 1 2-Step Distillation LoRA

## 出来ること

- LTX-2.5 distilledのStage 1に適用し、テキストからの動画生成・画像からの動画生成で映像と音声を含む初段を8ステップから2ステップにするLoRA。Stage 1専用で、refinerには適用しない。配布者は実験的で、素早いプレビュー向けと説明している。

## 目的・背景

- 配布者の説明では、LTX-2.5の二段階生成における初段の処理を短縮するためのコミュニティ製LoRA。配布者は、後段に1ステップrefinerや高速デコーダを組み合わせるComfyUIワークフローも掲載している。

## 収録ファイル

- モデルカード記載のファイルは、Stage 1 LoRAのComfyUIキー版とDiffusersキー版、および実験的なStage 2 1-step LoRAのComfyUIキー版とDiffusersキー版（各.safetensors）。Stage 2 LoRAは別のrefiner用で、対象のStage 1 LoRAと区別する。

## 実行条件

- モデルカードのDiffusers例はdiffusers、transformers、accelerateをインストールし、Lightricks/LTX-2.5を読み込んで本LoRAを適用する。例ではbfloat16、device_map="cuda"を指定し、コメントにはApple端末では"mps"に切り替えるとある。VRAM等の最低要件は同カードに記載なし。ComfyUI例ではワークフローごとに必要モデルが示され、SoL-2.3を使う構成はComfyUI-LTXVideoのAdaINノードを要すると説明される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のDiffusers例: `pip install -U diffusers transformers accelerate`を実行し、`DiffusionPipeline.from_pretrained("Lightricks/LTX-2.5", dtype=torch.bfloat16, device_map="cuda")`でパイプラインを作成、`pipe.load_lora_weights("lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA")`でLoRAを読み込む。プロンプトを`pipe(prompt=prompt).frames[0]`に渡し、`export_to_video(output, "output.mp4")`で書き出す。配布者の設定表ではStage 1 LoRA強度1.0、2ステップ、sigmas `1.0, 0.909375, 0.0`、Euler Ancestral、CFG 1、半解像度。続けてSoL refinerを使う構成はx2 latent upsample、AdaIN、1ステップ、sigmas `0.725, 0.0`、CFG 1。これらの設定・効果は配布者の記述であり、独立に再現確認していない。

## 変更履歴

- 2026-12-15: 初回登録
