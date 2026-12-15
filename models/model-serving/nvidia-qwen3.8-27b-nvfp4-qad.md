---
name: "NVIDIA Qwen3.8-27B-NVFP4-QAD"
genre: "model-serving"
url: "https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4-QAD"
model: "nvidia/Qwen3.8-27B-NVFP4-QAD"
license: "other"
flags: ["unverified"]
risk_notes: "投稿の配布ファイル19.9GBという値は、確認したモデルカード本文では確認できなかった。実際のVRAM要件や短いcontextでの具体的な運用条件も明記されておらず、投稿のVRAM別適合性は未確認。モデルカードのベンチマークはNVIDIAによる評価で、独立実測ではない。"
downloads: 11669
likes: 115
created: "2026-10-26"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127581620395811261"]
fetched_at: "2026-12-15T08:03:17Z"
---

# NVIDIA Qwen3.8-27B-NVFP4-QAD

## 出来ること

- NVIDIAのモデルカードでは、テキスト・画像・動画を入力しテキストを出力する27Bパラメータのモデルと説明されています。開発者向けの用途として、AIエージェント、チャットボット、RAGなどが挙げられています。カード記載の対応context長は最大262,144 tokensです。

## 目的・背景

- NVIDIAの説明によると、Qwen3.8-27BをNVFP4に量子化し、quantization-aware distillation（QAD）を適用したモデルです。カードは、ディスクサイズとGPUメモリ要件を約2.8倍削減するとしています。これは提供元の説明であり、個別環境での実測結果ではありません。

## 収録ファイル

- Hugging Face上の公式モデル配布ページにあるSafetensorsモデルです。モデルカードにはNVFP4 QAD 1.0、NVIDIA ModelOpt v0.48.0による量子化と記載されています。ライセンス欄はnvidia-open-model-licenseで、利用条件はNVIDIA Open Model Agreementが適用される旨が記載されています。

## 実行条件

- モデルカード記載の対応環境はNVIDIA Blackwell GPUとLinuxです。推論エンジンとしてvLLMおよびSGLangが挙げられています。実際に必要なVRAMはカードで具体的に示されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、vLLMは`vllm/vllm-openai:nightly`コンテナを使い、`vllm serve nvidia/Qwen3.8-27B-NVFP4-QAD --port 8000 --quantization modelopt --max-model-len 262144 --reasoning-parser qwen3`で起動します。SGLangの例では`lmsysorg/sglang:v0.5.23-cu130`コンテナを使い、`sglang serve --model-path nvidia/Qwen3.8-27B-NVFP4-QAD --port 30000 --context-length 262144 --reasoning-parser qwen3`で起動します。これらは公式モデルカード掲載の手順で、ここでは実環境での動作を確認していません。

## 変更履歴

- 2026-12-15: 初回登録
