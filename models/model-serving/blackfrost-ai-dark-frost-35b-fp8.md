---
name: "Dark-Frost-35B-FP8"
genre: "model-serving"
url: "https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-FP8"
model: "Blackfrost-AI/Dark-Frost-35B-FP8"
license: "apache-2.0"
downloads: 285
likes: 7
created: "2026-12-06"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "モデルカードでは実験的なリリースとされている。掲載するベンチマーク、性能、拒否率、推論速度に関する説明は配布者の報告であり、独立検証していない。記載された手順の実用性・再現性も未確認。公式資料では1Mコンテキスト運用に2基のGPUを使う設定例があるが、GPU機種別の実際の要件・性能は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:42:22.853253+00:00"
---

# Dark-Frost-35B-FP8

## 出来ること

- Hugging Faceのモデルカードは、Qwen4-35B-A3Bを基にした実験的なFP8派生モデルとして掲載し、Transformers、vLLM、SGLang、Docker Model Runnerでの利用例を案内している。カード記載のベンチマークや拒否率の数値は配布者の評価報告であり、独立した性能検証ではない。

## 目的・背景

- 配布者は、調査・OSINTや許可済みセキュリティ研究などを想定用途として挙げ、実験的なLayer-1 PLE調整モデルと説明している。用途や効果は配布者の説明である。モデルカードは、重要な運用に依存する前に管理された環境で十分に評価するよう記載している。

## 収録ファイル

- モデルカードによると、FP8重みは約61.0 GB、33シャード。Safetensors形式で、config、tokenizer/processor、ベンチマーク資料を含む。配布者の説明では、Qwen4-35B-A3BのMTP重みを更新し、主要モデル・vision・Blackfrost重みは変更していないとしている。

## 実行条件

- モデルカード記載の構成例では、vLLMコンテナ `vllm/vllm-openai:qwen4`、GPU 2基のtensor parallel、`--trust-remote-code`、`--tokenizer-mode qwen4` を指定している。61.0 GBの重みサイズと記載例は参照できるが、必要GPUメモリや機種別の実動作要件はここでは独立確認していない。Apache-2.0と表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードはvLLMの例として `vllm serve "Blackfrost-AI/Dark-Frost-35B-FP8"` を案内している。また、DockerでvLLMを起動する場合の例は、モデルを `/host/model` にマウントし、`vllm/vllm-openai:qwen4` を使って `--tensor-parallel-size 2` と `--max-model-len 1048576` を指定する。コマンドは掲載例の要約であり、動作確認済み手順とは扱わない。

## 変更履歴

- 2026-12-15: 初回登録
