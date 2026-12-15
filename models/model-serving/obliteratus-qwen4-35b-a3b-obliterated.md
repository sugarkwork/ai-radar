---
name: "Qwen4-35B-A3B-OBLITERATED"
genre: "model-serving"
url: "https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED"
model: "OBLITERATUS/Qwen4-35B-A3B-OBLITERATED"
license: "apache-2.0"
downloads: 465854
likes: 887
created: "2026-12-04"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "配布者が報告するベンチマーク値・拒否率・改変効果は独立検証していない。必要なハードウェア条件や実運用での再現性も確認できていない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/BasetaTube/status/2132094691239714854"]
fetched_at: "2026-12-15T06:55:43Z"
---

# Qwen4-35B-A3B-OBLITERATED

## 出来ること

- 配布元は、Qwen/Qwen4-35B-A3Bを基にした、拒否応答を除去したゼロLoRA改変モデルとして説明している。Hugging FaceのモデルカードにはTransformers、llama.cpp、vLLM、SGLang、Ollamaなどを使うロード・推論手順がある。

## 目的・背景

- 配布者は、再学習やFine-tuningを行わず重みを直接変更する手法で、拒否応答の低減と性能改善を狙ったと説明している。これは配布者の説明であり、独立した評価結果ではない。

## 収録ファイル

- 配布ページにはsafetensors形式のモデル重み、GGUF量子化版、設定・トークナイザー関連ファイルが掲載されている。

## 実行条件

- モデルカードにはTransformersでの利用例として最新のqwen4_moe対応版が必要との記載があるほか、Transformers、llama.cpp、vLLM、SGLang等の手順が示されている。必要なGPUメモリ等の具体的なハードウェア要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 例: Transformersでは `pip install -U transformers accelerate` の後、`pipeline("image-text-to-text", model="OBLITERATUS/Qwen4-35B-A3B-OBLITERATED")` を使う。llama.cppでは `llama serve -hf OBLITERATUS/Qwen4-35B-A3B-OBLITERATED:Q4_K_M` でサーバーを起動できる。配布元README掲載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
