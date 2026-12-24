---
name: "GLM-5.4 Uncensored GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF"
model: "AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "投稿の「16 GB GPUで動く」という主張はモデルカードで確認できない。カードでは12 GB GPUとRAM/NVMeへのオフロードを想定した実行は未検証とされている。IQ1_Mの容量は185.00 GBで、GPUメモリだけでの実行可否を示す資料ではない。"
downloads: 0
likes: 73
created: "2026-12-23"
updated: "2026-12-24"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2135903051630383515"]
fetched_at: "2026-12-24T09:47:38.608196+00:00"
---

# GLM-5.4 Uncensored GSQ-RCO GGUF

## 出来ること

- GLM-5.4をベースにしたGGUFテキスト生成モデル。配布者はIQ1_MとIQ2_XXSの2種類を掲載し、llama.cpp、vLLM、Ollamaなどでの利用例を案内している。モデルカード掲載の短文評価では、IQ1_M版は英語の拒否応答が未編集版25/32から編集版1/32に減ったと報告されている。これは配布者による限定条件下の評価で、一般的な性能や拒否の完全な除去を保証しない。

## 目的・背景

- AtomicChatによる実験的な量子化モデルで、Z.AIのGLM-5.4-BF16をベースとし、拒否応答を減らす編集を重みに含めたと説明されている。モデルカードはIQ1_Mを拒否応答の減少を重視する版、IQ2_XXSをより高精度を意図した実験版として区別している。

## 収録ファイル

- IQ1_Mは185.00 GB・5個のGGUFファイル、IQ2_XXSは211.42 GB・6個のGGUFファイル。カードは各版の分割ファイルを同じディレクトリに保持し、先頭の分割ファイルを読み込むよう案内している。SHA-256検証用ファイルも掲載。

## 実行条件

- モデルカードの例ではllama.cppのGLM Loop対応ビルドを使用。配布者はGPUテストを8基の40 GB A100で実施したと記載している。長いコンテキスト、ツール呼び出し、および12 GB GPUと32/64 GB RAM・NVMeオフロードを想定した実行は未検証と明記。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、llama.cppでの取得・起動例（`llama-server -m GLM-5.4-Uncensored-GSQ-RCO-IQ1_M-00001-of-00005.gguf ...`）と、vLLM、Ollama等の起動例がある。全分割ファイルを取得し、カード記載のSHA-256手順で検証してから利用する。

## 変更履歴

- 2026-12-24: 初回登録
