---
name: "libfive"
genre: "other"
url: "https://github.com/libfive/libfive"
repo: "libfive/libfive"
license: "unknown"
stars: 1700
language: "C++"
created: "2015-12-12"
updated: "2026-12-17"
forks: 184
open_issues: 117
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 7413
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132786618956468364"]
fetched_at: "2026-12-26T09:49:20.048469+00:00"
---

# libfive

## 出来ること

- f-repsを構築・操作・レンダリングするC++ライブラリ、形状・変換・CSG操作の標準ライブラリ、PythonとGuileのバインディング、Studio GUIを提供する。Studioはスクリプトのライブ編集と、モデル表面を押し引きしてスクリプト変数を変更する直接モデリング機能を備えるとREADMEに記載されている。

## 目的・背景

- ソリッドモデリング用の基盤。READMEはメッシュ生成について、watertight、manifold、階層的でfeature-preservingな三角形メッシュを生成すると説明している。これはREADME記載の機能説明であり、独立した実測結果ではない。

## 依存関係

- コアのビルドにはCMake 1.65以降、pkg-config、Eigen 3.3.x、libpng、Boost 1.65以降が必要。Guileバインディングは任意でGuile 2.2.1以降（macOS・Linuxのみ）、Pythonバインディングは任意でPython 3.7以降。Studioは任意で、GuileまたはPythonバインディングとQt 5.12以降が必要。

## 実行条件

- READMEではlibfiveとStudioはmacOS、Linux、Windowsに対応すると記載。Ubuntu 20.04 LTSをビルド例として案内し、20.04より前のUbuntuは公式サポート対象外。Windowsの例はVS2022とvcpkgを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUbuntu例では、依存パッケージを導入し、リポジトリをcloneした後、`mkdir build`、`cd build`、`cmake ..`、`make -j4`を実行し、ビルド後に`./studio/Studio`で起動する。GuileバインディングやStudioが不要なら、依存パッケージ導入時にそれぞれのパッケージを省けるとREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録
