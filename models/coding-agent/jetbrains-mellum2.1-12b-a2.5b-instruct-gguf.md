---
name: "JetBrains Mellum2.1 Instruct GGUF"
genre: "coding-agent"
url: "https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF"
model: "JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF"
license: "apache-2.0"
downloads: 35743
likes: 22
created: "2026-11-18"
updated: "2026-11-26"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126239622787404098"]
fetched_at: "2027-01-01T08:16:04Z"
---

# JetBrains Mellum2.1 Instruct GGUF

## 出来ること

- JetBrainsのMellum2.1 InstructをGGUF形式で利用できるモデル配布。公式カードは、直接回答するMoEモデルで、短いエージェント作業、サブエージェント、ツール呼び出し、小規模修正、コードに関する質問を用途として挙げている。SWE-bench Verified 40.4%などの評価値はJetBrainsによる自己報告。

## 目的・背景

- JetBrainsは、推論過程を外部化せず直接回答するモデルとして説明し、同社のリポジトリ検証タスクではMellum2.1 Thinkingより生成トークンがおよそ半分だったと報告している。長く難しい推論を要するタスクにはThinkingを案内している。これらの用途や性能の記述は配布者の説明・評価であり、独立した実測ではない。

## 収録ファイル

- 公式ページにはBF16、Q8_0、Q6_K、Q4_K_M、MXFP4_MOEのGGUF量子化ファイルとMTP関連ファイルの案内がある。掲載サイズは量子化ごとに異なる。

## 実行条件

- GGUFページはllama.cpp、Ollama、LM StudioなどのGGUF対応ランタイムを案内。llama.cppの公式手順ではmacOS/Linux、Windows、ソースビルド、Dockerの例を掲載している。モデルカードはコンテキスト長131,072を記載。実際に必要なメモリや速度は量子化、ランタイム、ハードウェア等に依存し、このページの記載だけでは個別環境の要件は確定しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでは、例として `llama serve -hf JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF:Q4_K_M` でローカルサーバーを起動し、`llama cli -hf JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF:Q4_K_M` で端末から実行する。Ollamaでは `ollama run hf.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF:Q4_K_M` の例がある。

## 変更履歴

- 2027-01-01: 初回登録
