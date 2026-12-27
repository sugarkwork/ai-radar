---
name: "Object Anchor"
genre: "3d-motion"
url: "https://github.com/GenuX-Tech/ObjectAnchor"
repo: "GenuX-Tech/ObjectAnchor"
license: "Apache-2.0"
stars: 5
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 103583
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載では法線条件モデルと1387シーンのHyperSceneサブセットが公開済み。非テクスチャメッシュ・セマンティックマップ・バウンディングボックス対応モデル、全データセット、学習コードは未公開。投稿のMiniMax H3という説明はREADMEの手順・実行条件から確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131874988449767781"]
fetched_at: "2026-12-27T07:43:32.507015+00:00"
---

# Object Anchor

## 出来ること

- READMEでは、法線などの制御動画、同じシーンとカメラ運動に対応するインスタンス形状NPZ、任意の初期フレーム画像、プロンプトを入力し、832×480の動画を生成する手順を掲載。READMEの説明では、InstRoPEがオブジェクトごとの固定アンカーと6自由度のカメラ・アンカー変換を用いて、オブジェクト中心の座標で注意機構が観測を扱えるようにする。オブジェクト一貫性やカメラ追従の品質主張は著者の説明であり、独立評価は未確認。

## 目的・背景

- READMEは、生成動画でオブジェクトの同一性やカメラの動きへの追従を扱うインスタンス中心の生成レンダラーとして紹介。技術要素としてInstRoPEと、インスタンス単位のメッシュ・注釈を含むHyperSceneデータセットを挙げている。

## 依存関係

- READMEの導入手順はPython 3.12の仮想環境を作成して `bash install.sh` を実行するもの。READMEに記載された試験環境はLinux、PyTorch 2.14（CUDA 12.6）。install.shの依存パッケージ詳細は提示されたREADMEだけでは確認できない。

## 実行条件

- README記載の試験構成はLinux、Python 3.12、PyTorch 2.14（CUDA 12.6）、A800 80 GB GPU 2基。推論例はCUDAデバイス0,1を指定し、`inference/inference.py` にプロンプト、制御動画、coverage NPZ、任意の初期フレーム、出力先を渡す。デフォルトのフレーム数は124。投稿者はMiniMax H3と2×80 GB GPUでテストしたと述べているが、MiniMax H3はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Python 3.12の仮想環境を作成して有効化し、`bash install.sh` を実行。次に `bash download.sh` で重みを取得し、CUDA_VISIBLE_DEVICES=0,1 と PYTHONPATH=src を設定して `python inference/inference.py` を実行する。`--prompt`、`--control-video`、`--coverage`、`--first-frame`、`--output` を指定する。READMEではcontrol-videoの例に法線動画を挙げ、coverageには同一シーン・カメラ運動のインスタンス形状NPZを指定すると説明している。

## 変更履歴

- 2026-12-27: 初回登録
