---
name: "Camera–LiDAR Fusion 3D Object Detection on KITTI (CenterPoint)"
genre: "other"
url: "https://github.com/rezatorabi13/Autonomous-driving"
flags: ["unverified"]
risk_notes: "unverified。精度と学習時間は作者報告。mAP 0.671はBEV中心距離による独自評価で、公式KITTI 3D IoU順位と直接比較できない。実車での安全性・実用性は確認できない。"
repo: "rezatorabi13/Autonomous-driving"
stars: 8
forks: 2
open_issues: 0
size_kb: 8812
language: "Python"
created: "2026-12-02"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tokufxug/status/2136279935660818784"]
fetched_at: "2026-12-25T04:13:39.801979+00:00"
---

# Camera–LiDAR Fusion 3D Object Detection on KITTI (CenterPoint)

## 出来ること

- READMEでは、前方カメラのResNet-34＋FPNとLiDARのPointPillars特徴をBEV上で融合し、車・歩行者・自転車の7自由度3DボックスをCenterPointで推定する構成を説明している。LiDAR点を画像へ投影し、対応する画像特徴をBEVセルに集約する。

## 目的・背景

- KITTIの校正情報を用いて画像と点群を対応付け、自動運転向け3D検出を学習・評価する。作者は検証500フレームでmAP 0.671と報告している。評価は中心距離0.5、1、2、4 mによるAPの平均。

## 依存関係

- READMEの表記はPython 3.10以上、PyTorch 2.x。開発用依存関係はpip install -e ".[dev]"で導入する。GPU学習にはCUDA版PyTorchを使用する。

## 実行条件

- READMEの既定手順ではKITTIの4,212フレーム、約11 GBを取得する。既存データはtraining/を含むディレクトリをdata.rootに指定できる。作者はRTX 4070 Laptop GPUで約45分と報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/rezatorabi13/Autonomous-driving.git で取得してリポジトリに移動し、pip install -e ".[dev]" を実行する。続いて python scripts/download_kitti.py --config configs/default.yaml、python scripts/train.py --config configs/default.yaml を実行する。評価は python scripts/evaluate.py runs/default/best.pt --out runs/default/metrics.json。

## 変更履歴

- 2026-12-25: 初回登録
