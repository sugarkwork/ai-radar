---
name: "Shifter"
genre: "model-serving"
url: "https://github.com/yufenghuang/shifter"
repo: "yufenghuang/shifter"
license: "Apache-2.0"
stars: 27
language: "Cuda"
created: "2026-11-27"
updated: "2026-11-28"
forks: 3
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2161
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/rS_alonewolf/status/2126925877581865262"]
fetched_at: "2026-11-30T04:35:04.245241+00:00"
---

# Shifter

## 出来ること

- 量子化された言語モデルをローカルGPUで推論し、OpenAI互換のチャットAPIとして提供する。READMEでは、対応するShifter GGUFチェックポイントをHugging Face IDまたはローカルGGUFパスで指定してテキスト生成を行うとしている。README記載の性能値は作者側の報告であり、ベンチマーク条件は各モデルで異なる。

## 目的・背景

- READMEによると、ShifterはSQおよびSHI形式で重みをコンパクトに保ち、ハードウェアの整数行列演算を使って推論するよう設計されている。性能や品質の比較値は、READMEに記載された作者側の測定結果。

## 依存関係

- 単一のNVIDIA GPU（compute capability 8.0以上）と、CUDA Toolkitに対応するドライバーが必要。ソースビルドにはC/C++20コンパイラー、CMake 3.28以上、CUDA Toolkit 13.2以上（13.x系列）が必要。GPUメモリーはモデルの重みと、設定したコンテキスト長・同時実行数に応じたリクエスト状態を収容できる必要がある。

## 実行条件

- READMEの対応構成はLinux x86-64またはAArch64、単一NVIDIA GPU、Python 3.10以上。Python 3.11以上の環境ではlauncherをインストールして起動するQuickstartが記載されており、初回起動時に管理ランタイムをセットアップする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上の環境で `pip install shifter-launcher` を実行し、続けて `shifter serve hif1000/Qwen3.8-27B-SQ4-GGUF` を実行する。初回起動時にモデルをダウンロードする。ソースから導入する場合はリポジトリをcloneし、RTX 50シリーズでは `pip install . -Ccmake.define.CMAKE_CUDA_ARCHITECTURES=120a`、その他の対応NVIDIA GPUでは `pip install .` とREADMEに記載されている。

## 変更履歴

- 2026-12-04: 初回登録
