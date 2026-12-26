---
name: "Unsloth Qwen4-35B-A3B GGUF"
genre: "other"
url: "https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF"
model: "unsloth/Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 45416287
likes: 4857
created: "2026-12-03"
updated: "2026-12-09"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2132295786654257161"]
fetched_at: "2026-12-26T21:42:45+00:00"
---

# Unsloth Qwen4-35B-A3B GGUF

## 出来ること

- モデルカードでは、テキストと画像を扱う因果言語モデルとして説明されている。推論フレームワークを通じたチャット補完の例も掲載。性能や用途の評価はモデルカード上の説明で、独立検証ではない。

## 目的・背景

- Qwen4-35B-A3BをベースにしたUnslothのGGUF量子化モデル。モデルカードには35Bパラメータ、3B活性化、ネイティブ1,048,576トークンのコンテキスト長と記載されている。

## 収録ファイル

- UD-IQ1_SからUD-Q8_0、BF16など複数の量子化・精度別ファイルと、MTPファイルが掲載されている。カード表示のファイルサイズは例としてUD-Q4_K_Mが35.2 GB、BF16が113 GB。

## 実行条件

- モデルカードにはllama.cpp、vLLM、Ollama、Docker Model Runnerなどの利用例がある。掲載例ではllama.cppはmacOS/LinuxまたはWindows、vLLMはpipで導入して実行する。ハードウェア適合性はページ上で個別表示されておらず、実際に必要なメモリや対応構成は選ぶファイルと実行環境による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama serve -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` でローカルサーバーを起動、または `llama cli -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` でCLI推論。Ollamaの例: `ollama run hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`。コマンドはモデルカード記載の手順であり、こちらでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
