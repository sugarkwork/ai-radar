---
name: "Strata"
genre: "model-serving"
url: "https://github.com/alesha-pro/Strata"
repo: "alesha-pro/Strata"
flags: ["unverified"]
risk_notes: "READMEに記載された速度、品質、VRAM使用量などの数値はリポジトリ作者の報告で、独立した第三者検証は確認できていません。実用性・再現性も未確認です。"
stars: 367
forks: 54
open_issues: 33
size_kb: 188022
language: "C++"
created: "2026-10-20"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134600201570549793"]
fetched_at: "2026-12-21T01:28:13.547061+00:00"
---

# Strata

## 出来ること

- CUDA推論エンジンとCPUビジョンツールをビルドし、README記載のQwen4モデル用パックを利用する手順が案内されています。READMEは、カスタムCUDAカーネルやGSQ-RCO対応などをこのforkの変更点として挙げています。速度や品質の数値は作者の報告です。

## 目的・背景

- READMEによると、これはNiko1221/Strataを基にした、alesha-proが保守する独立した長期forkです。ハードウェア対象の最適化や実験的変更をまとめたリポジトリと説明されています。

## 依存関係

- READMEのQuick StartではCUDA 12.8以降、CMake 3.24以降、Ninja、Python 3.10以降（numpy、regex）が必要とされています。

## 実行条件

- READMEのQuick Startでは、CUDAエンジンのビルド例として `CMAKE_CUDA_ARCHITECTURES=86` を指定しています。説明では86をRTX 3060〜3090、89をRTX 4090、120をRTX 5090向けとしています。別途、CPUビジョンツールのビルド例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリをcloneして `engine` をCMakeとNinjaで構成し、`STRATA_ENABLE_CUDA=ON`、`CMAKE_CUDA_ARCHITECTURES=86`、`STRATA_GEOMETRY=q4_lite`、`STRATA_WINDOW_MAX_T=64` を指定して `strata` をビルドします。続けて `terminal/tools/vision` から `strata-vision` をビルドできます。モデル用ファイル取得には `hf download` の例があり、対象リポジトリとファイル名がREADMEに記載されています。

## 変更履歴

- 2026-12-21: 初回登録
