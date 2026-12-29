---
name: "MVSNet & R-MVSNet"
genre: "other"
url: "https://github.com/YoYo000/MVSNet"
repo: "YoYo000/MVSNet"
license: "MIT"
stars: 1548
language: "Python"
created: "2018-07-04"
updated: "2021-06-02"
forks: 300
open_issues: 77
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6741
archived: false
flags: ["unverified"]
risk_notes: "点群のフィルタ・融合に使うfusibile経由の結果について、READMEは作者の実装より定量的に劣ると述べています。作者側の完全な後処理コードは提供されず、深度マップの変分リファインメントも未提供です。README記載の古い実行条件（CUDA 9.0、cuDNN 7.0、Python 2.7）が現在の環境で動くかは未確認です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137571782999904510"]
fetched_at: "2026-12-29T03:58:25.108202+00:00"
---

# MVSNet & R-MVSNet

## 出来ること

- 公式READMEでは、MVSNetを非構造の複数視点画像から深度マップを推定する深層学習アーキテクチャ、R-MVSNetをスケーラブルな学習ベースMVS再構成の拡張として説明しています。各視点の深度マップから点群を作るには後処理が必要です。

## 目的・背景

- ECCV 2018のMVSNetとCVPR 2019のR-MVSNetの研究実装です。READMEにはBlendedMVS、DTU、ETH3Dの学習・検証用データ、テスト用データ、事前学習モデルへのリンクがあります。

## 依存関係

- README記載の環境はCUDA 9.0、cuDNN 7.0、Python 2.7です。TensorFlowなどの依存パッケージはrequirements.txtからインストールする手順です。点群後処理には別リポジトリのfusibileが使われます。

## 実行条件

- READMEのテスト例はGTX 1080 Tiを記載しています。MVSNetとR-MVSNetで異なる最大幅・高さ・深度数の設定例があります。モデルチェックポイントと入力データフォルダを指定して実行します。別環境での互換性は確認されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まずリポジトリを取得し、記載のCUDA・cuDNN・Python環境とrequirements.txtの依存関係を用意します。事前学習モデルとテストデータを取得してtest.pyを実行し、出力された.pfm深度・確率マップをvisualize.pyで確認します。点群が必要な場合はREADME記載のfusibileをビルドし、depthfusion.pyを実行します。

## 変更履歴

- 2026-12-29: 初回登録
