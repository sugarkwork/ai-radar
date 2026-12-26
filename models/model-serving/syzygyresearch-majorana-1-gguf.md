---
name: "Majorana 1 GGUF"
genre: "model-serving"
url: "https://huggingface.co/SyzygyResearch/Majorana-1-GGUF"
model: "SyzygyResearch/Majorana-1-GGUF"
license: "apache-2.0"
downloads: 30698
likes: 45
created: "2026-12-09"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者が掲載した結果で、独立検証ではない。WindowsでこのモデルをMach上で動かす条件は確認できない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132748548487696775"]
fetched_at: "2026-12-26T12:10:04Z"
---

# Majorana 1 GGUF

## 出来ること

- Majorana 1のテキストモデル重みをGGUF形式で利用できる。公式カードにはllama.cpp-machを使ったCLI実行例がある。

## 目的・背景

- 配布者の説明では、Inkling-2-Miniの26.07Bテキストパラメータを低ビット量子化したGGUF。モデルカードは重みサイズとベンチマークを掲載している。ベンチマークは配布者の報告であり、独立検証ではない。

## 収録ファイル

- 1.5 bpw版（GGUF 5.01 GB、packed weights 4.89 GB、revision `1.5bpw`）と、1.716 bpw版（5.71 GB、packed weights 5.59 GB、revision `main`）。

## 実行条件

- 両版ともSyzygyResearch/llama.cpp-machが必要で、mainline llama.cppには重みのデコードに必要な演算がない。公式カードにCUDAビルド例がある。GGUFにはテキストモデルが含まれ、vision towerは含まれない。WindowsでのMach利用条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの手順は、`git clone https://github.com/SyzygyResearch/llama.cpp-mach`、`cd llama.cpp-mach`、`cmake -B build -DGGML_CUDA=ON`、`cmake --build build --config Release -j`。既定の1.716 bpw版は `./build/bin/llama-cli -hf SyzygyResearch/Majorana-1-GGUF -ngl 99 -fa on -c 32768 --temp 1.0`。1.5 bpw版は `hf download SyzygyResearch/Majorana-1-GGUF Majorana-1-1.5bpw.gguf --revision 1.5bpw --local-dir .` の後、`./build/bin/llama-cli -m Majorana-1-1.5bpw.gguf -ngl 99 -fa on -c 32768 --temp 1.0`。

## 変更履歴

- 2026-12-26: 初回登録
