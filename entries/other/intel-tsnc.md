---
name: "Texture Set Neural Compression (TSNC) SDK"
genre: "other"
url: "https://github.com/intel/tsnc"
repo: "intel/tsnc"
license: "MIT"
stars: 259
language: "C++"
created: "2026-11-17"
updated: "2026-12-09"
forks: 26
open_issues: 12
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1170
archived: false
flags: ["unverified"]
risk_notes: "READMEではAMD GPUで学習するとテクスチャセットの品質が低下する既知の問題があると記載。具体的な影響範囲や回避策はREADMEから確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2133141868674445390"]
fetched_at: "2026-12-26T02:47:38.807541+00:00"
---

# Texture Set Neural Compression (TSNC) SDK

## 出来ること

- Texture Set Neural Compression (TSNC) SDK。READMEはSDKの詳細なドキュメントが`docs`フォルダにあると案内している。

## 目的・背景

- READMEのタイトルは「Texture Set Neural Compression (TSNC) SDK」。圧縮方式の詳細や利用上の効果は、提示されたREADME本文では説明されていない。

## 依存関係

- READMEのWindows開発環境要件は、Visual Studio 2022のDesktop Development for C++、Windows 11 SDK 10.0.22621.0 for Desktop C++ x86 and x64、CMake 4.0以降、Shader Model 6.10対応の最新GPUドライバー。

## 実行条件

- READMEに記載された手順はWindows向け。AMD GPUで学習した場合にテクスチャセットの品質が低下する既知の問題があると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順：`git clone https://github.com/intel/tsnc`、`cd ./tsnc`、`git submodule update --init --recursive`、`cmake -B _build`、`cmake --build _build --config Release --parallel`。READMEはテスト実行例として、ビルド後に`cd ./_build`、`ctest -C Release -L Unit`も掲載している。

## 変更履歴

- 2026-12-26: 初回登録
