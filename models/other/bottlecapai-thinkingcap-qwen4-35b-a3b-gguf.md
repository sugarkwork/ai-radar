---
name: "ThinkingCap: Qwen 4 35B-A3B GGUF"
genre: "other"
url: "https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF"
model: "bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 85645
likes: 42
created: "2026-12-09"
updated: "2026-12-17"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2131563232531997017"]
fetched_at: "2026-12-27T13:46:54Z"
---

# ThinkingCap: Qwen 4 35B-A3B GGUF

## 出来ること

- Qwen4-35B-A3BをベースにしたThinkingCapのGGUF量子化モデルを、llama.cppや互換ランタイムでローカル実行できます。モデルカードにはllama.cpp、vLLM、Ollamaなどでの起動手順があります。画像入力にはmmprojファイルを使う例も掲載されています。

## 目的・背景

- 配布者は、このファインチューニングについて、ベースモデル比で出力トークンを平均29%削減し、平均精度76.7%を維持したと説明しています。GGUFの各量子化版についても評価値を掲載しています。これらはモデルカードに記載された配布者側の測定結果で、独立した追試ではありません。

## 収録ファイル

- BF16からIQ1_Sまで複数の量子化版、各版の分割GGUFファイル、画像入力用mmprojファイルが掲載されています。ファイル容量は量子化版により異なり、例としてQ4_K_Mは全ウェイト35.2 GBと記載されています。

## 実行条件

- モデルカードはllama.cppを使うmacOS、Linux、Windowsの手順、およびvLLM、Ollama等の利用例を掲載しています。必要なメモリ等の実行要件は、カードに示されたファイル容量だけでは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでは、カード記載の例として `llama serve -hf bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF:Q4_K_M` でサーバーを起動し、`llama cli -hf bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF:Q4_K_M` でCLI推論を実行します。環境別の導入例と他ランタイムの手順はモデルカードを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
