---
name: "NVIDIA CUTLASS"
genre: "other"
url: "https://github.com/NVIDIA/cutlass"
repo: "NVIDIA/cutlass"
license: "unknown"
stars: 10855
language: "C++"
created: "2017-11-30"
updated: "2026-12-18"
forks: 2236
open_issues: 973
commits_30d: 20
commit_cadence: "daily"
commits_90d: 52
size_kb: 82310
archived: false
flags: ["unverified"]
risk_notes: "提供された README ではライセンスを確認できず、ライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135073565380694142"]
fetched_at: "2026-12-22T00:28:58.106119+00:00"
---

# NVIDIA CUTLASS

## 出来ること

- 公式 README は、CUDA 上で高性能な行列積（GEMM）と関連演算を実装するための抽象化群と説明しています。データ型やタイル設定などを調整でき、Volta、Turing、Ampere、Ada、Hopper、Blackwell 世代向けの対応例を挙げています。また、C++ テンプレート抽象化に加えて、Python から CUDA カーネルを書く CuTe DSL を案内しています。

## 目的・背景

- 階層的な計算分解とデータ移動を再利用可能なソフトウェア部品に分け、独自カーネルやアプリケーションの構成要素として使えるようにすることを目的として説明されています。CuTe DSL は低レベルの CuTe 概念を保ちながら Python ネイティブのインターフェースを提供すると README は述べています。

## 依存関係

- 提供された README の確認可能な範囲では、必須依存関係の一覧を確認できません。

## 実行条件

- README が示す対象は CUDA と NVIDIA GPU アーキテクチャです。CuTe DSL の機能・対応範囲は対象アーキテクチャや機能ごとに異なります。提供された抜粋から、必要な CUDA Toolkit などの具体的なバージョン条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式 README は C++ Quick Start Guide と CuTe DSL Quick Start Guide を案内しています。抜粋内にコマンドや再現手順の本文は含まれていないため、ここでは具体的な実行手順を記載しません。

## 変更履歴

- 2026-12-22: 初回登録
