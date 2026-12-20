---
name: "WHAM: Reconstructing World-grounded Humans with Accurate 3D Motion"
genre: "3d-motion"
url: "https://github.com/yohanshin/WHAM"
repo: "yohanshin/WHAM"
flags: ["unverified"]
risk_notes: "依存関係と実行環境の詳細はREADME本文に記載されたリンク先資料を確認していないため不明です。"
stars: 1195
forks: 141
open_issues: 83
size_kb: 221
language: "Python"
created: "2023-12-08"
updated: "2024-04-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134639743262450154"]
fetched_at: "2026-12-20T20:14:09.124485+00:00"
---

# WHAM: Reconstructing World-grounded Humans with Accurate 3D Motion

## 出来ること

- 公式READMEは、動画から人間の3D動作を再構成する公式PyTorch実装と説明しています。README記載の効果に基づく説明で、独立した実機評価ではありません。

## 目的・背景

- 論文「WHAM: Reconstructing World-grounded Humans with Accurate 3D Motion」の実装として公開されています。

## 依存関係

- READMEは依存関係を含むデモデータを取得する手順を示していますが、依存パッケージやバージョンの詳細はリンク先のInstallation資料に委ねられており、このREADME本文からは確認できません。

## 実行条件

- デモ用SMPL人体モデルの取得にはSMPLおよびSMPLifyへの登録が必要とREADMEに記載されています。OS、Python等のバージョン条件はREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) SMPLとSMPLifyに登録する。2) `bash fetch_demo_data.sh` を実行してデモデータを取得する。3) `python demo.py --video examples/IMG_9732.mov --visualize` を実行する。既知のカメラ内部パラメータを指定する例として `python demo.py --video examples/drone_video.mp4 --calib examples/drone_calib.txt --visualize`、SLAMを省いてカメラ座標系の動作だけを得る例として `python demo.py --video examples/IMG_9732.mov --visualize --estimate_local_only` も掲載されています。

## 変更履歴

- 2026-12-20: 初回登録
