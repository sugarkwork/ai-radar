---
name: "Qwen-Image-Edit-2511"
genre: "image-gen"
url: "https://huggingface.co/Qwen/Qwen-Image-Edit-2511"
model: "Qwen/Qwen-Image-Edit-2511"
license: "apache-2.0"
downloads: 211089
likes: 1623
created: "2025-12-17"
updated: "2025-12-23"
flags: ["unverified"]
risk_notes: "投稿者が挙げた24～32GB VRAM環境での実行可否は、公式モデルカードに記載がなく未確認。公式カードの掲載モデルは20Bパラメータ、BF16。量子化版など別配布物の条件はこの登録では確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:37:10Z"
---

# Qwen-Image-Edit-2511

## 出来ること

- 画像を入力し、テキスト指示に沿って編集した画像を生成するモデル。公式モデルカードは、人物の特徴の維持、複数人物画像の融合、LoRA効果の統合、工業デザインや幾何学的な補助線生成などを強化点として説明している。これらは提供者の説明であり、独立した実機評価ではない。

## 目的・背景

- Qwen-Image-Edit-2509からの更新版として公開され、画像の変化抑制、人物の一貫性、LoRA、工業デザイン、幾何推論の改善を掲げている。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリに、processor、scheduler、text_encoder、tokenizer、transformer、vae等のモデル構成ファイルがある。掲載モデルはSafetensors、20Bパラメータ、BF16。

## 実行条件

- 公式カードの例はPython、PyTorch、Diffusersを使い、BF16でロードしてCUDAへ配置する。Hugging Faceの利用例にはdiffusers、transformers、accelerateのインストールが示され、AppleデバイスではMPSへ切り替えるコメントがある。必要なGPUメモリ量や、投稿にある各PC構成での実行可否は公式カードに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例ではDiffusersのQwenImageEditPlusPipelineにモデルID「Qwen/Qwen-Image-Edit-2511」を指定してロードし、画像とpromptを渡して推論、結果画像を保存する。複数画像を渡す例では、imageに画像配列、promptに編集指示を設定してpipelineを実行する。

## 変更履歴

- 2026-12-27: 初回登録
