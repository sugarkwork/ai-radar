---
name: "Open X-Embodiment"
genre: "other"
url: "https://github.com/google-deepmind/open_x_embodiment"
repo: "google-deepmind/open_x_embodiment"
stars: 2135
forks: 134
open_issues: 57
size_kb: 30324
language: "Jupyter Notebook"
created: "2023-10-20"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2137285248333557829"]
fetched_at: "2026-12-28T09:49:18.539269+00:00"
---

# Open X-Embodiment

## 出来ること

- 複数のロボットデータセットをRLDSエピソード形式で扱うための資料を提供する。READMEにはデータセットの可視化と学習・推論用バッチ作成を示すColab、およびRT-1-Xチェックポイントでオフラインエピソード上の推論を行うColabが案内されている。

## 目的・背景

- オープンなロボットデータを統一形式にまとめ、後続処理で利用しやすくすることを目的としている。

## 依存関係

- READMEは、データセットの読み込み例としてTensorFlow Datasets（tfds.load）を挙げ、RT-1-Xの推論例としてTensorFlowチェックポイント用Colabを案内している。すべての利用方法に必要な依存関係の一覧はREADMEに記載されていない。

## 実行条件

- RT-1-Xの説明では、入力はロボット作業空間カメラのRGB画像とタスク文字列。手首・手持ちカメラ画像や深度は入力に含まれないと記載されている。READMEは推論Colabを案内するが、必要なハードウェアや実行環境の全条件は示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのDataset Colabでデータセットの可視化例とバッチ作成例を確認する。2. RT-1-Xを試す場合は、READMEから推論Colabを開き、オフラインエピソードで推論と予測・正解アクションの重ね合わせを行う。データセットが見つからない場合、READMEはgsutilで指定データセットを `~/tensorflow_datasets/` に手動コピーしてから `tfds.load` する方法を案内している。

## 変更履歴

- 2026-12-28: 初回登録
