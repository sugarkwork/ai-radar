---
name: "Chroma1-HD"
genre: "image-gen"
url: "https://huggingface.co/lodestones/Chroma1-HD"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。投稿の厚塗り・欧米アート調カートゥーンへの適性と自然言語理解の強さは、公式資料で比較検証を確認できていない。公式モデルカードは特定の安全フィルターへの調整を行っていないと説明している。"
model: "lodestones/Chroma1-HD"
downloads: 132604
likes: 493
created: "2025-08-08"
updated: "2025-10-23"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/freeman1266/status/2134969057862369290"]
fetched_at: "2026-12-22T14:13:00Z"
---

# Chroma1-HD

## 出来ること

- テキストから静止画像を生成する。配布者は画風・概念・キャラクターの追加学習用途も挙げている。動画生成モデルではない。

## 目的・背景

- 配布者によると、FLUX.1-schnellを基にした8.9Bパラメータの画像生成基盤モデル。専門用途向けの追加学習の土台として設計されている。

## 収録ファイル

- 公式リポジトリにはChroma1-HD.safetensors、Diffusers用のモデル構成、ComfyUI_Chroma1-HD_T2I-workflow.json、作例画像、READMEがある。

## 実行条件

- 公式手順ではDiffusers、PyTorch、Transformers、SentencePiece、Accelerateを使用する。ComfyUIの場合は動作するComfyUI、Chromaチェックポイント、T5 XXL Text Encoder、FLUX VAE、ワークフローJSONが必要。必要VRAMの下限は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusersの公式例では依存ライブラリを導入し、ChromaPipeline.from_pretrained("lodestones/Chroma1-HD", torch_dtype=torch.bfloat16)で読み込む。CPUオフロードを有効にし、プロンプトを渡して生成画像を保存する。ComfyUIではT5をmodels/clip、VAEをmodels/vae、チェックポイントをmodels/diffusion_modelsに配置し、付属JSONを読み込む。

## 変更履歴

- 2026-12-22: 初回登録
