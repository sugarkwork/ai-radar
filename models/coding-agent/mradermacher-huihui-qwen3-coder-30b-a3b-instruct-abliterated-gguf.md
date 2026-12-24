---
name: "Huihui Qwen3 Coder 30B A3B Instruct Abliterated GGUF"
genre: "coding-agent"
url: "https://huggingface.co/mradermacher/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated-GGUF"
model: "mradermacher/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にある24 GB GPUや32 GB Macでの実行可否、生成速度、コード生成品質、クラウド通信やログが発生しないという主張は、この配布ページでは確認できない。量子化ファイルのサイズだけでは実行時の必要メモリは確定しない。"
downloads: 163313
likes: 20
created: "2025-08-03"
updated: "2025-08-03"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mingzi206/status/2123344435975250292"]
fetched_at: "2026-12-24T23:45:56Z"
---

# Huihui Qwen3 Coder 30B A3B Instruct Abliterated GGUF

## 出来ること

- コード生成向けのQwen3-Coder派生モデルをGGUF量子化版で利用できる。配布ページには複数の量子化形式とファイルサイズが掲載されており、llama.cpp、Ollama、Docker Model Runnerなどの利用例がある。

## 目的・背景

- 配布者は、huihui-aiの「Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated」を静的量子化したものと説明している。元モデルの作者は、abliterationによる拒否応答の除去を試みた粗削りな概念実証と説明している。拒否応答の挙動やコード生成の実用性は独立に検証されていない。

## 収録ファイル

- Q2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0のGGUFファイルが掲載されている。配布ページの一覧ではQ4_K_Mは18.7 GB。

## 実行条件

- 配布者の手順はllama.cppを使い、モデル識別子に「:Q4_K_M」を指定して実行するもの。macOS/Linux、Windowsのwinget、ソースビルド、Dockerの例が掲載されている。投稿が挙げる特定GPUやMacのメモリ容量での実行可否、実行時メモリ、速度は配布ページで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例：llama.cppでは「llama serve -hf mradermacher/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated-GGUF:Q4_K_M」または「llama cli -hf mradermacher/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated-GGUF:Q4_K_M」。Ollamaでは「ollama run hf.co/mradermacher/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated-GGUF:Q4_K_M」。

## 変更履歴

- 2026-12-24: 初回登録
