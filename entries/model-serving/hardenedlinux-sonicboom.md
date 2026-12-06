---
name: "SonicBoom"
genre: "model-serving"
url: "https://github.com/hardenedlinux/SonicBoom"
repo: "hardenedlinux/SonicBoom"
license: "GPL-3.0"
stars: 41
language: "C++"
created: "2026-09-28"
updated: "2026-12-05"
forks: 3
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23414
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/rS_alonewolf/status/2129074284098355228"]
fetched_at: "2026-12-06T06:35:06.865416+00:00"
---

# SonicBoom

## 出来ること

- C++/CUDA製のネイティブ推論ランタイム。READMEはRTX 3050 8GBでのコード編集ベンチマークと、ホストメモリからエキスパートをストリーミングしてQwen3.6-35B-A3Bを動かす機能を説明している。性能値は作者による報告。

## 目的・背景

- READMEは、Pythonインタープリター、pip、wheelツリーを推論に使わないランタイムとして説明している。C ABIを公開し、GNU Guileを第一級言語としている。

## 依存関係

- READMEのQuick start記載要件は、Linux x86-64、g++-13、CMake、Ninja、CUDA 13.0（最低対応は12.0）、NVIDIA GPU、GNU Guile 3.0とguile-json 4.7.3。ビルド時にSonicCross v0.0.2も必要。

## 実行条件

- READMEではsm_86上でテスト済みと記載。CUDA 13.0がデフォルトのツールキット。詳しい条件はREADMEが案内するdocs/build.mdを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone --recursive https://github.com/hardenedlinux/SonicBoom`、`cd SonicBoom`、`tools/mlir/build-mlir.sh`を実行し、`cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSONICBOOM_USE_CUDA=ON`、`cmake --build build`でビルドする。続いてモデルを`models/`へ取得し、`LD_LIBRARY_PATH=build/core guile -L bindings/guile/scheme`で起動する。READMEにはQwen2.5-7B-InstructのGGUF取得例がある。

## 変更履歴

- 2026-12-06: 初回登録
