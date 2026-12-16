---
name: "BlenderProc"
genre: "3d-motion"
url: "https://github.com/DLR-RM/BlenderProc"
repo: "DLR-RM/BlenderProc"
license: "GPL-3.0"
stars: 3866
language: "Python"
created: "2019-10-10"
updated: "2026-01-20"
forks: 541
open_issues: 117
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 96064
archived: false
flags: []
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
risk_notes: ""
sources: ["https://x.com/thegreatest_sv/status/2121676287030841805"]
fetched_at: "2026-12-16T01:45:07.608911+00:00"
---

# BlenderProc

## 出来ること

- BlenderProcは、Blenderを使った手続き型のレンダリングパイプラインです。オブジェクトの読み込み、配置や物理特性の設定、マテリアル・照明・カメラの設定、RGB・ステレオ・深度・法線・セグメンテーション画像のレンダリング、HDF5・COCO・BOP形式での出力に対応するとREADMEに記載されています。

## 目的・背景

- READMEでは、シーンを構築または読み込み、カメラ位置を設定してレンダリングする用途を説明しています。投稿はAIによる3Dモデル生成ツールとして紹介していますが、READMEに記載された機能は手続き型のシーン構築とレンダリングであり、その説明は確認できませんでした。

## 依存関係

- BlenderのPython環境からBlender APIを使う必要があります。READMEにはpipでの導入方法と、Gitから取得して開発モードでインストールする方法が示されています。

## 実行条件

- READMEによると、通常のPythonではなくBlenderProcのCLIからスクリプトを実行します。例: `blenderproc run <your_python_script>`。pip導入後は `blenderproc quickstart` で例を実行できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `pip install blenderproc` で導入し、`blenderproc quickstart` を実行します。例では簡単なシーンを作成してレンダリングし、`output/0.hdf5` に保存します。結果の表示には `blenderproc vis hdf5 output/0.hdf5` を使います。実機での実行は確認していません。

## 変更履歴

- 2026-12-16: 初回登録
