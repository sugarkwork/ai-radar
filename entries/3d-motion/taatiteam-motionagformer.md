---
name: "MotionAGFormer"
genre: "3d-motion"
url: "https://github.com/TaatiTeam/MotionAGFormer"
repo: "TaatiTeam/MotionAGFormer"
license: "Apache-2.0"
stars: 238
language: "Python"
created: "2023-08-22"
updated: "2024-03-09"
forks: 48
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9043
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137307549221417014"]
fetched_at: "2026-12-28T05:32:54.856334+00:00"
---

# MotionAGFormer

## 出来ること

- 単眼映像を入力に、2D人体関節検出を介して3D人体ポーズを推定するモデル。READMEにはHuman3.6MとMPI-INF-3DHP向けのデータ前処理、学習、評価手順と、動画デモの実行手順が掲載されています。XS・S・B・Lの4サイズについて、フレーム数やパラメータ数、計算量、データセット別の重み配布リンクも示されています。

## 目的・背景

- WACV 2024論文「MotionAGFormer: Enhancing 3D Human Pose Estimation With a Transformer-GCNFormer Network」の公式PyTorch実装として公開されています。

## 依存関係

- README記載の開発環境はPython 3.8.10、PyTorch 2.0.0、CUDA 12.2です。依存パッケージはリポジトリのrequirements.txtからインストールする手順です。

## 実行条件

- READMEのデモ手順では、YOLOv3とHRNetの事前学習済みモデル、およびMotionAGFormerの重みを指定ディレクトリに配置し、動画をdemo/videoに置いて `python demo/vis.py --video sample_video.mp4` を実行します。学習・評価には対象データセットの準備と設定ファイルが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ手順に従い、YOLOv3・HRNetの事前学習済みモデルとMotionAGFormerの重みを所定のディレクトリに配置し、動画を `./demo/video` に置いて `python demo/vis.py --video sample_video.mp4` を実行します。これはREADME記載の手順であり、ここでは実機での実行確認はしていません。

## 変更履歴

- 2026-12-28: 初回登録
