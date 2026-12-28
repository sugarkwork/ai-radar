---
name: "PaperAvocado-9B-GGUF"
genre: "image-gen"
url: "https://huggingface.co/mradermacher/PaperAvocado-9B-GGUF"
model: "mradermacher/PaperAvocado-9B-GGUF"
license: "apache-2.0"
downloads: 2588
likes: 2
created: "2026-12-09"
updated: "2026-12-09"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2130979589279428831"]
fetched_at: "2026-12-28T02:31:36Z"
---

# PaperAvocado-9B-GGUF

## 出来ること

- PaperAvocado-9BのGGUF量子化ファイルを配布。上流論文は、手法説明から編集可能な学術図のSVGを生成するモデルとして説明している。

## 目的・背景

- 配布者は、このリポジトリを上流モデルの静的量子化版として説明している。論文の評価結果は著者らの報告であり、このGGUF配布物を独立に検証した結果ではない。

## 収録ファイル

- 配布ページにはQ2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0、f16と、mmproj-Q8_0・mmproj-f16が記載されている。ページ記載のサイズは約4.1～18.5 GB（mmprojを除く）。

## 実行条件

- ページではllama.cpp、Ollama、Docker Model Runnerなどでの利用例を案内。必要メモリや特定環境での実行可否は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama serve -hf mradermacher/PaperAvocado-9B-GGUF:Q4_K_M` または `llama cli -hf mradermacher/PaperAvocado-9B-GGUF:Q4_K_M`。Ollamaの例: `ollama run hf.co/mradermacher/PaperAvocado-9B-GGUF:Q4_K_M`。

## 変更履歴

- 2026-12-28: 初回登録
