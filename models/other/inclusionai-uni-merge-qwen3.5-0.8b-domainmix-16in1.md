---
name: "Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1"
genre: "other"
url: "https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1"
model: "inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1"
license: "apache-2.0"
downloads: 439
likes: 51
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "性能値は配布元の自己申告。評価手順や独立検証はこのページから確認できず、実用時の性能は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/27_bishal/status/2137020663366029380"]
fetched_at: "2026-12-27T03:28:58.560189+00:00"
---

# Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1

## 出来ること

- 配布元は、Qwen3.5-0.8Bを基盤に、LLMと画像対応モデルを含む16個の専門モデルを統合したチェックポイントとして公開しています。配布元記載の評価では、MMLUは3.86から52.84、GSM8Kは0から48.98。これらは配布者の報告値で、独立実測ではありません。

## 目的・背景

- 配布元の説明では、ModuleFitによる階層的なFP64 activation fittingを使い、追加学習なしで複数の専門モデルを統合したものです。配布元は推論オーバーヘッドなしと説明しています。いずれも配布者の主張であり、実環境での再現性は未確認です。

## 収録ファイル

- 配布ページではbfloat16のSafetensorsチェックポイントとして掲載され、モデルサイズは1.75 GB、パラメータ数は約0.9Bと記載されています。

## 実行条件

- 配布ページにTransformers、vLLM、SGLangを使う例があります。Transformers例はPyTorchとTransformersを使用し、モデルをbfloat16で読み込みます。必要なGPUメモリなどの具体的な最低要件はページ上で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- TransformersではAutoProcessorとAutoModelForImageTextToTextでモデルを読み込み、processor.apply_chat_templateで入力を整えてmodel.generateを呼び出す例が掲載されています。vLLMでは `vllm serve inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 --dtype bfloat16 --max-model-len 20480` の例があります。

## 変更履歴

- 2026-12-27: 初回登録
