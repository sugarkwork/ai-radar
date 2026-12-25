---
name: "GoLeM"
genre: "model-serving"
url: "https://github.com/eranelbaz/golem"
repo: "eranelbaz/golem"
stars: 1
forks: 0
open_issues: 18
size_kb: 49994
language: "Rust"
created: "2026-09-19"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 97
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2136236439478153426"]
fetched_at: "2026-12-25T02:19:51.786411+00:00"
---

# GoLeM

## 出来ること

- MoE LLMをOpenAI互換およびAnthropic互換のAPIで提供する。READMEではGLM-5.3-Flash、DeepSeek-V4.1-Flash、Qwen4-35B-A3Bを測定対象、GLM-4.7-FlashとQwen3.6-35B-A3Bを実験的対応としている。メモリ配置の確認、スケジューリング設定の探索、複数モデルの切り替え、リクエスト単位の思考制御を提供する。

## 目的・背景

- MoEの専門家重みを必要に応じてディスクからRAM、VRAMへ移し、GPUメモリに収まらないモデルを扱う設計。著者は、ディスクから取得した専門家も行列積をGPUで実行すると説明している。

## 依存関係

- Rust 1.99以上、CMake、C++コンパイラ、OpenMP（libgomp）、libclang、AMD ROCm/HIP 7.2.4以上。モデル取得にhf CLI、テストにcargo-nextestを使用する。

## 実行条件

- LinuxとAMD GPUのROCm/HIP構成が対象。READMEではNVIDIA/CUDA、macOS、Windowsは未対応。著者の測定環境はRX 7900 XTX 24 GiB、RAM 96 GB、NVMe SSD 2台。READMEによるとVRAMやRAMに収まらない重みはディスクから読み出す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリ直下で `cargo build --release` を実行する。
2. `hf download unsloth/GLM-5.3-Flash-GGUF --include "UD-IQ4_XS/*" --local-dir <model-dir>` でモデルを取得する。
3. `target/release/golem plan <model-dir>/UD-IQ4_XS/GLM-5.3-Flash-UD-IQ4_XS-00001-of-00005.gguf --ctx 32768` でメモリ配置を確認する。終了コード2は収まらないことを示す。
4. `target/release/golem serve <model-dir>/UD-IQ4_XS/GLM-5.3-Flash-UD-IQ4_XS-00001-of-00005.gguf --port 8080 --ctx 32768 --n-predict 4096 --prefill-stream` で起動する。

## 変更履歴

- 2026-12-25: 初回登録
