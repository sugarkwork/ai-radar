---
name: "Tiiny/Qwen4-35B-A3B-Q4_0-QAT"
genre: "model-serving"
url: "https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT"
model: "Tiiny/Qwen4-35B-A3B-Q4_0-QAT"
license: "apache-2.0"
downloads: 571
likes: 4
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "QATによる品質維持や性能に関する記述は配布者の説明であり、独立した再現・実用確認はしていない。GGUF配布先のREADMEにはllama.cppの必要ビルド条件やVRAM等の説明があるが、対象のBF16モデルカードには具体的な実行環境要件の記載が限られる。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134259012874932304"]
fetched_at: "2026-12-21T21:19:59Z"
---

# Tiiny/Qwen4-35B-A3B-Q4_0-QAT

## 出来ること

- 配布者は、本モデルをQwen4-35B-A3BのPure-Q4_0量子化向けQATチェックポイントと説明している。カードによれば重みはBF16のsafetensors形式で、llama.cpp等でPure Q4_0 GGUFへ量子化して利用する想定。事前変換済みGGUFは別リポジトリ Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF にある。

## 目的・背景

- 配布者の説明では、元のBF16モデルに対するon-policy distillationを用い、linear/MoE等の重みをstrict pure Q4_0量子化する条件で学習・評価したモデル。性能維持の主張は独立検証していない。

## 収録ファイル

- 対象モデルカードはBF16 safetensors重みと、tokenizer互換のchat templateおよびマルチモーダルprocessorファイルを記載。GGUF本体とmmprojは別リポジトリに掲載されており、対象モデルの収録物とは区別する。

## 実行条件

- 対象カードは標準的なTransformers/vLLM chat templateとマルチモーダルprocessorに言及するが、必要なハードウェアや最小メモリ、具体的なバージョン条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象カード記載の変換例: `llama-quantize --pure <model-bf16.gguf> <model-pure-q4_0.gguf> Q4_0`。説明上はllama.cppでの変換を想定し、前段のBF16 GGUF変換方法や依存バージョンの詳細はこのカードには記載されていない。

## 変更履歴

- 2026-12-22: 初回登録
