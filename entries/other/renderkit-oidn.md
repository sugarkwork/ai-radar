---
name: "Intel Open Image Denoise"
genre: "other"
url: "https://github.com/RenderKit/oidn"
repo: "RenderKit/oidn"
stars: 2156
forks: 206
open_issues: 66
size_kb: 34781
language: "C++"
created: "2019-01-28"
updated: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135104771040194760"]
fetched_at: "2026-12-21T23:46:55.644555+00:00"
---

# Intel Open Image Denoise

## 出来ること

- レイトレーシングで生成した画像向けのノイズ除去ライブラリ。学習済みフィルターはノイズのあるカラー画像を処理でき、アルベドや法線などの補助バッファも利用できる。READMEは、目標品質に応じて必要なサンプル数を大幅に減らせる場合があると説明している。

## 目的・背景

- 確率的レイトレーシングやパストレーシングに含まれるモンテカルロノイズを除去するためのライブラリ。C/C++ APIを備え、既存または新規のレンダリングソフトへの統合を想定している。

## 依存関係

- ソースビルドにはGit LFS、CMake 3.15以降、C++11コンパイラー、Python 3が必要。CPUデバイスのビルドにはISPC 1.30.0以降とTBB 2017以降が必要。Intel GPU向けSYCLデバイスのビルドには、README記載のoneAPI DPC++ Compilerのいずれかが必要。

## 実行条件

- 実行にはSSE4.1対応Intel 64またはARM64 CPUと64-bit版Windows、Linux、macOSが必要。READMEにはベンダー別GPUの対応アーキテクチャとドライバー要件も記載されている。Intel専用GPUをLinuxで使う場合はResizable BARが必須で、Windowsでは強く推奨。Apple GPUにはmacOS Ventura以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース取得コマンドは `git clone --recursive https://github.com/OpenImageDenoise/oidn.git`。Git LFSが必要で、READMEはLFSなしでは一部ファイルが無効になりコンパイルに失敗すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
