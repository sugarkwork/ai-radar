---
name: "SparkTraining"
genre: "other"
url: "https://github.com/RustingStudio/SparkTraining"
repo: "RustingStudio/SparkTraining"
license: "Apache-2.0"
stars: 1
language: "Rust"
created: "2026-12-22"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 3331
archived: false
flags: ["unverified"]
risk_notes: "元のコーパス、教師応答、optimizer state、実験チェックポイントは含まれません。READMEは結果がデータ・ハードウェア・学習スケジュールに依存すると説明しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137177687420530924"]
fetched_at: "2026-12-27T17:50:08.397180+00:00"
---

# SparkTraining

## 出来ること

- RustでSpark言語モデルをCPUまたはNVIDIA GPU上で学習できます。モデルごとのフォルダにアーキテクチャ、tokenizer、学習レシピがあり、独自データを使えます。READMEには10Mおよび50Mモデルの学習・調整手順、チェックポイント再開、評価手順への案内があります。

## 目的・背景

- Sparkモデルの設計と学習実験を再現・変更するためのコードとレシピを提供します。公開モデルの学習レシピを独自データに適用できます。READMEは学習結果がデータ、ハードウェア、学習スケジュールに依存すると説明しています。

## 依存関係

- README記載のビルド環境はLinux、最近のstable Rust toolchain、Bash、C compiler。ビルド時にRustingBrain 6.1.0 crateを使用します。SparkV1.1のレシピにはPython 3、GNU sed、patchが必要です。CUDA学習にはCUDA toolkit、NVCC、NVRTC、cuBLAS、対応するhost compilerが必要です。

## 実行条件

- CPUのSparkV1.1例は `bash models/spark-v1.1-50m/build.sh --cpu` の後に `bash examples/spark11.sh --cpu`。GPU例はbuildに `--cuda`、実行に `--gpu` を指定します。10Mモデルは `cargo build --locked --release --bins` と `bash examples/smoke.sh` でスモーク例を実行できます。独自データはUTF-8で1行1文書とし、train/validation分割、重複除去、対応tokenizerでのpackが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SparkV1.1をCPUで試す場合、リポジトリルートから `bash models/spark-v1.1-50m/build.sh --cpu`、続けて `bash examples/spark11.sh --cpu` を実行します。GPU利用時はCUDA対応でbuildし、例を `--gpu` で実行します。独自データでは先にtrain/validationを分割し、各splitをモデルに合ったtokenizerでpackしてから学習レシピを実行します。

## 変更履歴

- 2026-12-27: 初回登録
