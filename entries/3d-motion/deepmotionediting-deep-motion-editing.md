---
name: "Deep-motion-editing"
genre: "3d-motion"
url: "https://github.com/DeepMotionEditing/deep-motion-editing"
repo: "DeepMotionEditing/deep-motion-editing"
license: "BSD-2-Clause"
stars: 1737
language: "Python"
created: "2020-04-20"
updated: "2024-07-12"
forks: 263
open_issues: 65
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 70361
archived: false
flags: ["unverified"]
risk_notes: "READMEはライブラリが開発中と記載しています。実機での動作、現在の配布物の取得可否、再現性は未確認です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135722099297948126"]
fetched_at: "2026-12-23T19:17:34.197032+00:00"
---

# Deep-motion-editing

## 出来ること

- 3Dキャラクターアニメーションの編集ライブラリ。READMEでは、モーションのリターゲティングとモーションスタイル転送を主要機能として挙げ、BVH形式のアニメーションファイルを読み込み、編集、可視化・レンダリングする構成を説明しています。リターゲティングでは事前学習済みモデルを使うデモを実行でき、スタイル転送では付属デモのほか、OpenPoseで動画から2D関節位置を抽出して利用する手順が案内されています。

## 目的・背景

- SIGGRAPH 2020で発表された「Skeleton-Aware Networks for Deep Motion Retargeting」と「Unpaired Motion Style Transfer from Video to Animation」に基づく機能をまとめたライブラリです。READMEはライブラリが開発中としています。

## 依存関係

- README冒頭ではPython 3.7以上、PyTorch 1.5.0以上、Blender 2.8以上のバッジを掲示しています。Blender可視化の説明ではBlender 2.80のPython APIラッパーに言及し、外部Pythonライブラリを使う場合のBlender付属Python環境について説明しています。全機能に必要な依存パッケージの一覧は、提供されたREADME本文では確認できません。

## 実行条件

- READMEの前提条件はLinuxまたはmacOS、Python 3、CPUまたはNVIDIA GPUとCUDA・CuDNNです。事前学習済みデモはBVH形式のアニメーションファイルを使い、リターゲティングではデータセットのMixamoディレクトリを `retargeting/datasets` に置いて `cd retargeting`、`sh demo.sh` を実行します。動画由来のスタイル入力には、先にOpenPoseで2D関節位置を抽出する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リターゲティングのデモは、README記載のGoogle DriveまたはBaidu Diskからテストデータを取得し、展開した `Mixamo` ディレクトリを `retargeting/datasets` に置きます。その後、リポジトリ内で `cd retargeting`、`sh demo.sh` を実行します。結果は `retargeting/examples` に保存されるとREADMEに記載されています。スタイル転送のデモは `sh style_transfer/demo.sh` で実行し、出力先は `style_transfer/demo_results` とされています。

## 変更履歴

- 2026-12-23: 初回登録
