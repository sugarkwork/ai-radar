---
name: "TrackWAM"
genre: "3d-motion"
url: "https://github.com/Zeying-Gong/TrackWAM"
repo: "Zeying-Gong/TrackWAM"
license: "unknown"
stars: 17
language: "Python"
created: "2026-12-01"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 17398
archived: false
flags: ["unverified"]
risk_notes: "実用性や再現性は独立確認していない。README記載の性能値・ベンチマーク結果は作者側の報告であり、独立実測ではない。LICENSEバッジはApache-2.0を示すが、測定値ではlicense=unknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/OmAI_lab/status/2135752298077008249"]
fetched_at: "2026-12-23T20:19:35.948837+00:00"
---

# TrackWAM

## 出来ること

- READMEはTrackWAM-v1をRGB-onlyまたはRGB+UWB入力の推論ベースラインとして説明し、EVT-BenchとForkTrack-Benchでの評価ハーネス、動画を使う単体推論デモを案内している。README上の性能・実ロボット試行の数値は作者側の報告であり、ここでは独立確認していない。

## 目的・背景

- READMEは、視覚入力からターゲットの予測ダイナミクスを学習し、平面SE(2)軌道を生成するWorld-Action ModelとしてTrackWAMを位置づけている。また、ForkTrack-Benchを3DGSシーンと複数の追跡タスクからなるベンチマークとして紹介している。

## 依存関係

- READMEのQuickstartではPython 3.10のconda環境を作り、リポジトリをcloneしてrequirements.txtをインストールする。READMEは単体推論時にTrackWAM-v1チェックポイント（1.32 GB）とMeta DINOv2 ViT-S/14重み（84 MB）を自動取得すると記載。独自動画にはffmpegまたはopencv-pythonが必要とされる。

## 実行条件

- READMEは初回実行時に重みを取得する推論デモを案内し、独自MP4/MOV動画では最初のフレームの対象バウンディングボックスを指定する手順を示す。Isaac Simを使った閉ループ評価には追加の3DGSシーン等が必要と記載。README記載の条件に基づく情報で、実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- conda create -n trackwam python=3.10 -y
conda activate trackwam
git clone https://github.com/Zeying-Gong/TrackWAM.git
cd TrackWAM
pip install -r requirements.txt
python demo_infer.py --output outputs/demo_rgb.png

## 変更履歴

- 2026-12-23: 初回登録
