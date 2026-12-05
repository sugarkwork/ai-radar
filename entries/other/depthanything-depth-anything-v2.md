---
name: "Depth Anything V2"
genre: "other"
url: "https://github.com/DepthAnything/Depth-Anything-V2"
repo: "DepthAnything/Depth-Anything-V2"
stars: 9218
forks: 950
open_issues: 244
size_kb: 46233
language: "Python"
created: "2024-06-13"
updated: "2026-03-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2119803446295699789"]
fetched_at: "2026-11-25T10:19:41.896065+00:00"
---

# Depth Anything V2

> 出典の確認日時: 2026-11-25 10:18 UTC ～ 2026-11-25 10:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像から相対深度マップを推定でき、READMEには画像・動画向けの実行スクリプトが案内されている。Small、Base、Largeの事前学習済みモデルが掲載されている。READMEはV2がV1より細部と頑健性で優れると説明している。

## 目的・背景

- 単眼画像向けの相対深度推定モデル。READMEによると、V2ではDINOv2の中間特徴を使用する。

## 依存関係

- READMEの導入手順はリポジトリを取得し、requirements.txtの依存関係をインストールするもの。推論例ではPyTorchとOpenCVを使用する。Transformers経由で使う場合は最新のTransformersが必要とREADMEに記載されている。

## 実行条件

- READMEの推論例はCUDA、Apple MPS、CPUから利用可能なデバイスを選ぶ。案内されたチェックポイントをダウンロードし、checkpointsディレクトリに配置する必要がある。Transformers経由の利用ではHugging Faceへの接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従ってリポジトリをcloneし、requirements.txtをインストールして、案内されたチェックポイントをcheckpointsディレクトリに配置する。画像の例: `python run.py --encoder vitl --img-path assets/examples --outdir depth_vis`。動画の例: `python run_video.py --encoder vitl --video-path assets/examples_video --outdir video_depth_vis`。

## 変更履歴

- 2026-12-05: 初回登録
