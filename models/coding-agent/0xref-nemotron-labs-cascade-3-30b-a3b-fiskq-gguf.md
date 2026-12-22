---
name: "Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/0xref/Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF"
model: "0xref/Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF"
license: "other"
downloads: 11176
likes: 14
created: "2026-12-19"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "量子化別の必要VRAM・Macメモリ、品質評価および「thinking loopsを防ぐ」とする設定の効果は配布者のページ上の記述であり、独立した実機検証は確認していない。記載の容量目安や実行条件が利用環境で満たされるかは未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2135191138760032441"]
fetched_at: "2026-12-22T02:45:38.413548+00:00"
---

# Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF

## 出来ること

- 配布者の説明では、NVIDIA Nemotron-Labs-Cascade-3-30B-A3Bを元にしたstock llama.cpp GGUF量子化モデル。llama.cpp、Ollama、Docker Model Runnerなどでテキスト生成に使う手順がページに掲載されている。

## 目的・背景

- 配布者は、複数の量子化方式からメモリ容量や品質指標に応じて選べるようにしたGGUF版として紹介している。元モデルは30B total / 3B activeのhybrid Mamba-2 + MoEと説明されている。

## 収録ファイル

- ページ掲載の量子化ファイル例: Q5_0_XL 24.41 GB、Q5_0 21.82 GB、IQ4_NL 18.53 GB、MXFP4 17.12 GB。ページは「100% stock llama.cpp GGUF」と説明する。

## 実行条件

- ページ記載の容量目安は、Q5_0_XLが32 GB GPUまたは36 GB以上のMac、Q5_0が24 GB VRAM、IQ4_NLが24 GB VRAM（huge context）、MXFP4が24 GB VRAM。llama.cppのQuick Start例はQ5_0ファイルを指定し、-ngl 99、-fa on、-c 32768、--jinja、--temp 1.0、--top-p 0.95、--top-k 0を設定する。容量・対応状況の実機確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページのllama.cpp手順（macOS/Linux）では `curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf 0xref/Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF:IQ4_NL` でローカルサーバーを起動するか、`llama cli -hf 0xref/Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF:IQ4_NL` で端末から推論する。Windows向けには `winget install llama.cpp` の後に同じ `llama serve` / `llama cli` コマンドを示している。Ollamaでは `ollama run hf.co/0xref/Nemotron-Labs-Cascade-3-30B-A3B-FiskQ-GGUF:IQ4_NL`。いずれもページ掲載の手順で、動作は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
