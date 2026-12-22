---
name: "NeDO Houdini"
genre: "3d-motion"
url: "https://github.com/Nuuuuk/nedo-houdini"
flags: ["unverified"]
risk_notes: "動作・再現性は独立検証していない（unverified）。性能値はREADMEの作者報告。"
repo: "Nuuuuk/nedo-houdini"
stars: 81
forks: 5
open_issues: 1
size_kb: 17994
language: "Python"
created: "2026-12-09"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134465095266873601"]
fetched_at: "2026-12-21T12:04:46.179331+00:00"
---

# NeDO Houdini

## 出来ること

- HoudiniのSOPノードで布、ソフトボディ、剛体を制約やジョイント付きでシミュレーションする。NeDOバックエンドは布とソフトボディ、NeDO in Newtonは剛体とジョイントにも対応する。Newton側では移動するコライダーの摩擦で剛体を運べないとREADMEに記載されている。

## 目的・背景

- Vellumに似たノード構成でNeDOのソルバーをHoudiniから利用するためのツール。作者はRTX 3090 Tiでサンプルを試験し、1フレーム約70〜200msと報告している。シーンと設定によって異なる。

## 依存関係

- Houdini、NVIDIA GPU、PyTorch、Newton、newton-neural、NeDOとそのチェックポイント。Install.batが専用Python環境を構成し、上流から必要なNeDOを取得する。

## 実行条件

- READMEの試験環境はWindows 11、Houdini 22.0.466、RTX 3090 Ti。ディスクは約5 GB。その他のOSやGPUでの動作条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 配布物を保持するフォルダーに展開する。
2. Houdiniを閉じてInstall.batを実行する。
3. HoudiniのSOPでTabメニューからNeDOノードを追加する。
4. Bodies、ConstraintsまたはJoint、Solverを配置し、Geometry、Constraints、Colliderを対応する入出力同士で接続する。
5. タイムラインを再生する。剛体を含む場合、AutomaticはNeDO in Newtonを選択する。

## 変更履歴

- 2026-12-22: 初回登録
