---
name: "Intel OSPRay"
genre: "other"
url: "https://github.com/RenderKit/ospray"
repo: "RenderKit/ospray"
license: "Apache-2.0"
stars: 1123
language: "C++"
created: "2013-06-20"
updated: "2026-12-24"
forks: 203
open_issues: 55
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 31696
archived: false
flags: ["unverified"]
risk_notes: "READMEはrelease v3.3.0 (devel)と記載。投稿文の「photorealistic rendering」は独立に確認されていない性能・画質の主張として扱う。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137691565443420666"]
fetched_at: "2027-01-01T18:08:02.314459+00:00"
---

# Intel OSPRay

## 出来ること

- Intel OSPRayは、インタラクティブな表面・ボリューム可視化アプリケーションにレイトレーシング描画を組み込むためのオープンソースのレンダリングライブラリ。READMEではIntel Architecture CPU、Intel Xe GPU、Aarch64/ARM64 CPUを対象として説明している。GPU実装はbeta statusで、Intel Arc GPU（Linux/Windows）およびData Center GPU Flex/Max（Linux）に対応すると記載されている。

## 目的・背景

- ラップトップからワークステーション、HPC計算ノードまで利用できる、スケーラブルでポータブルな高性能・高忠実度の可視化向けレイトレーシングエンジンとして説明されている。

## 依存関係

- ビルドにはCMake、C++11対応コンパイラ、ISPC 1.30.0以降、Embree 4.3.3以降が必要。ボリューム描画は既定で有効で、Open VKL 2.0.1以降を利用する。rkcommonも必要。任意機能として、denoiserにはOpen Image Denoise 2.3.0以降、MPIモジュールにはMPIライブラリとGoogle Snappyが必要。

## 実行条件

- READMEではLinux、Mac OS X、Windowsをサポート対象としている。x86_64 CPUはSSE4.1以上、ARM64 CPUはNEON対応が必要。GPUビルドにはSYCLコンパイラとCMake 3.25.3以降が必要。GPU実装はbeta statusとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CMake Superbuildを使う場合、OSPRayソース内のscripts/superbuildを指定してビルドする。

```sh
mkdir build
cd build
cmake [<OSPRAY_SOURCE_DIR>/scripts/superbuild]
cmake --build .
```

Windowsでは64 bitのgeneratorを選ぶ例として、`cmake -G "Visual Studio 17 2022" [<OSPRAY_SOURCE_DIR>/scripts/superbuild]` が示されている。

## 変更履歴

- 2027-01-01: 初回登録
