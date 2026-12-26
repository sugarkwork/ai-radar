---
name: "Qwen3.8-27B-super-adapter"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter"
model: "harness-hub/Qwen3.8-27B-super-adapter"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値は配布者による記載で、独立実測ではない。SWE-bench Proはhard 51タスクを用い、1試行・100ステップ・131,072トークンの条件。単一エージェントでthinkingを無効にする場合は専用アダプターが有利との記載がある。GGUF版は再評価されていない。"
downloads: 1232
likes: 79
created: "2026-11-16"
updated: "2026-11-27"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2123915800386167113"]
fetched_at: "2026-12-26T05:58:31Z"
---

# Qwen3.8-27B-super-adapter

## 出来ること

- Qwen/Qwen3.8-27Bを基盤に、pi、Hermes Agent、OpenCodeの3環境向けに学習されたLoRAを結合したアダプター。モデルカードにはvLLMでの配信と各エージェントからの利用、llama.cpp向けGGUF版、PEFTで基盤モデルへマージする手順がある。

## 目的・背景

- 配布者は、複数のコーディングエージェントで使える単一アダプターを目指したと説明している。配布者の評価では、thinking有効時にSWE-bench Pro hard 51でpiは74.0%から74.0%、Hermes Agentは45.1%から60.8%、OpenCodeは47.1%から66.7%。各値は配布者が示す評価条件内の結果であり、一般的な性能保証ではない。

## 収録ファイル

- モデルカードでLoRAアダプターの配布を確認。モデルカードは3つの専門アダプターをそれぞれ重み0.5で結合し、rank 96になったと説明している。Apache-2.0表記。

## 実行条件

- モデルカード記載のvLLM例はQwen/Qwen3.8-27Bを基盤とし、LoRAを有効化してmax-model-len 131072を指定する。piの例はNode.js 22.19以降を指定。Hermes Agentは少なくとも64,000トークンのコンテキストが必要と記載される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのPEFT例では、AutoModelForCausalLM.from_pretrained("Qwen/Qwen3.8-27B")で基盤モデルを読み、PeftModel.from_pretrained(base, "harness-hub/Qwen3.8-27B-super-adapter")でアダプターを適用する。vLLMの起動例とpi、Hermes Agent、OpenCodeの接続設定もモデルカードに掲載。

## 変更履歴

- 2026-12-26: 初回登録
