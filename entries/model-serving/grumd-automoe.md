---
name: "automoe"
genre: "model-serving"
url: "https://github.com/grumd/automoe"
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIで不明。利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "grumd/automoe"
stars: 3
forks: 1
open_issues: 1
size_kb: 3507
language: "C++"
created: "2026-12-13"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135332779457974395"]
fetched_at: "2026-12-22T12:54:00.862595+00:00"
---

# automoe

## 出来ること

- GGUFモデルの重み、expert cache、KV cacheをGPUとホストRAMへ自動配置する。READMEではQwen4-35BのMTP、DFlash2外部engram、vision mmproj GGUFをサポートすると説明。対応GPUは1～2台で、2台ではtensor parallelを使用する。

## 目的・背景

- 作者は起動時にPCIe、RAM、CPUの速度を測定し、手動調整を減らす設計と説明している。KVのRAMオフロードや量子化によるメモリ節約を選択できる。性能比較は作者が掲載した特定構成の測定結果であり、他環境での性能は未確認。

## 依存関係

- Linux、CMake 3.28以降、Ninja、C++20コンパイラ、CUDA Toolkit 13以降。付属presetはccacheを使用する。DFlash2利用時はdraft GGUFが必要。

## 実行条件

- モデルのGGUFファイルを指定する。GPUアーキテクチャはnativeまたは明示値を使用。既定の待受先は127.0.0.1:8080。GPU数は1～2台。ライセンス条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `cmake --preset release`、`cmake --build --preset release` を実行する。続いて `./build/release/bin/automoe --model Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf` で起動する。モデルパスは配置先に合わせる。特定GPU向けには直接ビルド時に `-DCMAKE_CUDA_ARCHITECTURES=86` などを指定できる。

## 変更履歴

- 2026-12-22: 初回登録
