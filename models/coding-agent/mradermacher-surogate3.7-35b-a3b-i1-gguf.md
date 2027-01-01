---
name: "Surogate3.7-35B-A3B-i1-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/mradermacher/Surogate3.7-35B-A3B-i1-GGUF"
model: "mradermacher/Surogate3.7-35B-A3B-i1-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "この候補はSurogate公式配布ではなく、mradermacherによるweighted/imatrix量子化版。モデルカードにあるサイズや量子化形式は確認できるが、投稿にあるDGX Sparkでの同時8エージェントや長文脈の性能値がこのGGUF版でも得られるかは確認できない。"
downloads: 2377
likes: 1
created: "2026-11-22"
updated: "2026-11-23"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126005564069367821"]
fetched_at: "2026-12-31T23:49:32Z"
---

# Surogate3.7-35B-A3B-i1-GGUF

## 出来ること

- Surogate 3.7を基にしたweighted/imatrix量子化GGUFを配布。Q2_KからQ6_Kまで複数の量子化形式があり、ページにはllama.cpp、Ollama、Docker Model Runnerなどで使う例がある。

## 目的・背景

- Surogate 3.7はツール連携や複数段階の作業を想定したモデル。候補ページはその量子化版を提供している。元モデルの用途説明やベンチマーク値は開発元の記述であり、このGGUF版で独立に確認された性能値ではない。

## 収録ファイル

- 掲載例はi1-Q2_K（約13.3 GB）、i1-Q4_K_M（約21.8 GB）、i1-Q6_K（約29.3 GB）など。ページは視覚モデルと記載し、mmprojファイルがあれば静的量子化リポジトリ側にあるとしている。

## 実行条件

- GGUF対応ランタイムが必要。ページにはllama.cppでの起動例として `llama serve -hf mradermacher/Surogate3.7-35B-A3B-i1-GGUF:Q4_K_M` を掲載。量子化ファイルサイズは示されているが、実行時に必要なVRAM・RAMや長文脈時のメモリ量は候補ページから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 候補ページのllama.cpp例では、llama.cppを導入してから `llama serve -hf mradermacher/Surogate3.7-35B-A3B-i1-GGUF:Q4_K_M` を実行する。Ollamaでは `ollama run hf.co/mradermacher/Surogate3.7-35B-A3B-i1-GGUF:Q4_K_M` の例も掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
