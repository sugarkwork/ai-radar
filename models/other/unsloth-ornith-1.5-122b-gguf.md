---
name: "Ornith-1.5-122B-GGUF"
genre: "other"
url: "https://huggingface.co/unsloth/Ornith-1.5-122B-GGUF"
model: "unsloth/Ornith-1.5-122B-GGUF"
license: "mit"
downloads: 1287835
likes: 119
created: "2026-10-20"
updated: "2026-10-21"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ornith_/status/2112625802613547361"]
fetched_at: "2026-12-15T08:24:19Z"
---

# Ornith-1.5-122B-GGUF

## 出来ること

- Ornith-1.5-122BのGGUF量子化モデル。配布ページには、llama.cppやOllamaなどでの実行例、およびOpenAI互換サーバーを通じた利用例が掲載されています。モデルカードは、ツール呼び出しや最大262,144トークンのコンテキストを説明しています。これらは配布元の説明であり、この候補についての独立した動作確認ではありません。

## 目的・背景

- 元投稿は、UnslothによるOrnith-1.5-122BのGGUF配布開始を告知しています。配布ページでは、モデルをMoEの122Bモデルとして紹介し、単一GPUでのデプロイを想定したモデルと説明しています。

## 収録ファイル

- 配布ページには、UD-IQ1_M、UD-IQ2_XXS、UD-IQ3_XXS、UD-Q2_K_XL、UD-Q3_K_XL、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0、BF16などのGGUF量子化ファイルが表示されています。掲載サイズは約40.4～249 GBです。

## 実行条件

- 配布ページ記載のvLLM利用条件はvLLM 0.19.1以上、SGLang利用条件は0.5.9以上です。Transformers利用条件として5.8.1以上も記載されています。元モデルのサービング例では単一80GB GPUと説明されていますが、GGUF各量子化版や他の実行環境での必要メモリ・性能は個別に確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページにあるOllamaの例: `ollama run hf.co/unsloth/Ornith-1.5-122B-GGUF:UD-Q4_K_XL`。llama.cppの例: `llama serve -hf unsloth/Ornith-1.5-122B-GGUF:UD-Q4_K_XL`。いずれも配布元掲載の手順で、ここでは実行していません。

## 変更履歴

- 2026-12-15: 初回登録
