---
name: "Qwen3.8-27B super-adapter (GGUF LoRA)"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter-GGUF"
model: "harness-hub/Qwen3.8-27B-super-adapter-GGUF"
license: "apache-2.0"
downloads: 2749
likes: 47
created: "2026-11-16"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mingzi206/status/2126234855155581082"]
fetched_at: "2027-01-01T19:52:36Z"
---

# Qwen3.8-27B super-adapter (GGUF LoRA)

## 出来ること

- Qwen3.8-27BのGGUFベースモデルに重ねて使う、F16形式・約956 MB・rank 96のLoRAアダプター。配布者はpi、Hermes Agent、OpenCodeの3種のコーディングエージェント向けアダプターを統合したものと説明している。llama.cppでの利用例としてベースGGUFとアダプターを読み込み、ローカルAPIサーバーを起動する手順が掲載されている。

## 目的・背景

- 配布者は、3つのエージェント向けに個別学習したアダプターを統合し、複数のハーネスで使えるようにしたと説明している。掲載ベンチマークはBF16アダプターをvLLMで評価した投稿者側の結果。GGUF版はllama.cppで再評価されておらず、量子化したベースモデルでは結果が変わり得るとカードに明記されている。

## 収録ファイル

- Qwen3.8-27B-super-adapter-lora-F16.gguf（約956 MB）。アダプター単体であり、別途Qwen3.8-27BのGGUFベースモデルが必要。

## 実行条件

- モデルカードのllama.cpp例は、ggml-org/Qwen3.8-27B-GGUFのQ8_0ベースモデルと本アダプターをダウンロードし、`llama serve`に`--lora`で渡す構成。カードはQ8_0を推奨例として挙げ、より低ビットの量子化では学習時のBF16ベースからの差が大きくなると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、`hf download ggml-org/Qwen3.8-27B-GGUF Qwen3.8-27B-Q8_0.gguf --local-dir .`と`hf download harness-hub/Qwen3.8-27B-super-adapter-GGUF Qwen3.8-27B-super-adapter-lora-F16.gguf --local-dir .`で両ファイルを取得し、`llama serve -m Qwen3.8-27B-Q8_0.gguf --lora Qwen3.8-27B-super-adapter-lora-F16.gguf -c 131072 --port 8080 --alias qwen3.8-super`で起動する。これらは配布者が掲載した手順で、ここでは実行していない。

## 変更履歴

- 2027-01-01: 初回登録
