---
name: "Qwen3.8-27B-hermes-adapted-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-hermes-adapted-GGUF"
model: "harness-hub/Qwen3.8-27B-hermes-adapted-GGUF"
license: "apache-2.0"
downloads: 1959
likes: 18
created: "2026-11-16"
updated: "2026-11-27"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2123598465523384741"]
fetched_at: "2026-12-25T08:47:53Z"
---

# Qwen3.8-27B-hermes-adapted-GGUF

## 出来ること

- Qwen3.8-27Bに適用するHermes Agent向けLoRAアダプター。llama.cppでベースモデルのGGUFと併用し、Hermes Agentの接続先として公開できる。単独で推論するフルモデルではない。

## 目的・背景

- 配布元によると、Hermes Agent内で強化学習したLoRAのGGUF変換版。カードに掲載されたSWE-bench ProとTerminal-Bench 2.1の結果は、vLLMで動かしたBF16版の評価。GGUF版の性能はllama.cppでは再評価されていない。

## 収録ファイル

- Qwen3.8-27B-hermes-lora-F16.gguf（約319 MB、F16）。README.mdとバナー画像も収録。ベースモデルは別途用意する。

## 実行条件

- 対応するQwen3.8-27BのGGUF、LoRAを読み込めるllama.cpp、Hermes Agentを使用する。配布元はQ8_0を例示し、低ビット量子化では学習時の挙動から離れやすいと説明している。Hermes Agent向けのコンテキストは少なくとも64,000トークン。必要メモリやOS別の動作保証はカードからは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ggml-org/Qwen3.8-27B-GGUFからQwen3.8-27B-Q8_0.gguf、対象リポジトリからQwen3.8-27B-hermes-lora-F16.ggufを取得する。llama serveにベースを-m、アダプターを--loraで指定し、enable_thinkingをfalse、コンテキストを65536、ポートを8080に設定する。Hermes Agentの設定でproviderをcustom、defaultをqwen3.8-hermes、base_urlをhttp://localhost:8080/v1に指定する。

## 変更履歴

- 2026-12-25: 初回登録
