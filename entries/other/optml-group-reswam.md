---
name: "ResWAM"
genre: "other"
url: "https://github.com/OPTML-Group/ResWAM"
repo: "OPTML-Group/ResWAM"
stars: 5
forks: 0
open_issues: 2
size_kb: 1918
language: "Python"
created: "2026-11-03"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123227259402059927"]
fetched_at: "2026-12-24T11:42:31.674327+00:00"
---

# ResWAM

## 出来ること

- ロボットの行動チャンクと、現在の画像から将来画像への視覚特徴の変化を学習するResidual World-Action Model。READMEには学習・評価コード、LIBERO-Plus／RoboTwin 2.0／RoboDojo向け設定、公式チェックポイントの案内がある。

## 目的・背景

- READMEでは、将来観測全体を予測する既存方式は静的な背景のコピーに学習が偏りやすいと説明し、凍結したDINOv3特徴空間で現在と将来の特徴差分を学習対象にする方法を紹介している。性能値はREADMEに記載された著者側の報告であり、独立した再測定ではない。

## 依存関係

- README記載のコア環境はPython 3.10、PyTorch 2.6.0（CUDA 12.4）、transformers 5.2.0。モデルとしてRynnBrain-1.1-2BとDINOv3-B/16を使用する。公式学習実行で使う追加カーネルはflash-linear-attention 0.4.2とcausal-conv1d。ベンチマークごとに別のシミュレーター環境も必要。

## 実行条件

- READMEはコア環境のセットアップスクリプトと、LIBERO-Plus、RoboTwin 2.0、RoboDojoのシミュレーター環境セットアップを案内している。LIBERO-PlusではImageMagick（libmagickwand）が必要。チェックポイントの取得にはhuggingface_hubを使う手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/OPTML-Group/ResWAM.git`、`cd ResWAM`、`bash scripts/env/setup_reswam.sh --download-weights`。評価対象に応じて `setup_libero_plus.sh`、`setup_robotwin2.sh`、`setup_robodojo.sh` も実行する。

## 変更履歴

- 2026-12-24: 初回登録
