---
name: "MaterialX"
genre: "3d-motion"
url: "https://github.com/AcademySoftwareFoundation/MaterialX"
repo: "AcademySoftwareFoundation/MaterialX"
license: "Apache-2.0"
stars: 2334
language: "C++"
created: "2017-07-05"
updated: "2026-12-14"
forks: 481
open_issues: 344
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 35
size_kb: 237216
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「Opus 5.5」向けの利用や、エージェント連携についてはREADMEで確認できない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/0xclayo/status/2121916191987929594"]
fetched_at: "2026-12-18T18:13:29.790252+00:00"
---

# MaterialX

## 出来ること

- MaterialXは、コンピューターグラフィックスのマテリアルやルック開発の内容を、アプリケーションやレンダラー間でプラットフォームに依存せず記述・交換するためのオープン標準。READMEでは、MaterialXグラフからGLSLシェーダーを生成して結果を表示するMaterialX Viewerも説明されている。

## 目的・背景

- READMEによると、MaterialXは2012年にIndustrial Light & Magicで始まり、2017年にオープンソースとして公開。2021年にAcademy Software Foundationのホストプロジェクトとなった。

## 依存関係

- PythonバインディングはPyBind11を基盤とする。

## 実行条件

- C++17対応コンパイラーが必要。README記載の対応環境はVisual Studio 2017以降、GCC 8以降、Clang 5以降。PythonバインディングはPython 3.9以降に対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CMakeを用意する。
2. CMakeでMaterialXライブラリのルートを指定し、利用するプラットフォームとコンパイラー向けのC++プロジェクトを生成する。
3. 必要に応じて`MATERIALX_BUILD_PYTHON`、`MATERIALX_BUILD_VIEWER`、`MATERIALX_BUILD_GRAPH_EDITOR`を選択する。

## 変更履歴

- 2026-12-18: 初回登録
