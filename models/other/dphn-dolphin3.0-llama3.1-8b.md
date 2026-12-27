---
name: "Dolphin 3.0 Llama 3.1 8B"
genre: "other"
url: "https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B"
model: "dphn/Dolphin3.0-Llama3.1-8B"
license: "llama3.1"
flags: ["unverified"]
risk_notes: "投稿にある「8GBで実行可能」というハードウェア条件はモデルカードで確認できない。必要VRAM、量子化別の実行条件、性能は不明。"
downloads: 5193
likes: 452
created: "2024-12-29"
updated: "2026-11-21"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2131252624481734719"]
fetched_at: "2026-12-27T21:15:41Z"
---

# Dolphin 3.0 Llama 3.1 8B

## 出来ること

- モデルカードでは、コーディング、数学、エージェント用途、function calling、一般用途向けのinstruction-tunedモデルと説明されている。これらは作者側の説明であり、独立した性能評価を示すものではない。

## 目的・背景

- 作者側は、システムプロンプトやアラインメントを利用者が設定できる汎用ローカルモデルとして紹介している。カードには「Dolphin does not impose its ethics or guidelines on you」とある。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式のモデルが掲載されており、モデルサイズは8Bパラメータ、Tensor typeはBF16と表示されている。

## 実行条件

- カードはOllama、LM Studio、Hugging Face Transformers、vLLM、SGLang、TGIを利用方法として挙げる。具体的な必要VRAMや対応OSは記載を確認できず、投稿にある8GBでの実行条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載のOllama手順は、Ollamaをインストールし、`ollama run hf.co/cognitivecomputations/Dolphin3.0-Llama3.1-8B-GGUF:Q4_0`を実行してから、`/set system <your system prompt>`でシステムプロンプトを設定するもの。カードはChatML形式を使用すると説明している。

## 変更履歴

- 2026-12-27: 初回登録
