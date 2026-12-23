---
name: "ByteTrack"
genre: "3d-motion"
url: "https://github.com/FoundationVision/ByteTrack"
flags: ["unverified"]
risk_notes: "READMEの導入例は旧URL（ifzhang/ByteTrack）を使用。対象はFoundationVision/ByteTrack。性能値は作者報告であり、環境やデータによって変わる。"
repo: "FoundationVision/ByteTrack"
stars: 6872
forks: 1160
open_issues: 335
size_kb: 81445
language: "Python"
created: "2021-08-27"
updated: "2024-06-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:47:58.157797+00:00"
---

# ByteTrack

## 出来ること

- 動画の物体検出枠を時系列で関連付け、物体のIDと軌跡を推定する。低スコアの検出枠も既存の軌跡との類似度で照合する。作者はMOT17でMOTA 80.3、IDF1 77.3、29.6 FPSと報告している。

## 目的・背景

- 遮蔽などで検出スコアが低下した物体を閾値だけで除外すると、追跡が途切れる。低スコアの検出枠を再照合して真の物体を回収し、背景の検出を除外する。

## 依存関係

- READMEのホスト向け手順ではrequirements.txt、Cython、pycocotools、cython_bboxを使用する。モデル学習にはCOCO事前学習済みYOLOXへのリンクがある。

## 実行条件

- Python 3での導入手順とDocker構築例がある。Docker起動例はGPU、X11、カメラデバイスを使用し、特権モードを指定する。必要なPythonやCUDAのバージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのホスト向け手順に沿って、対象リポジトリを取得し、ByteTrackディレクトリで `pip3 install -r requirements.txt`、`python3 setup.py develop`、`pip3 install cython`、`pip3 install 'git+https://github.com/cocodataset/cocoapi.git#subdirectory=PythonAPI'`、`pip3 install cython_bbox` を順に実行する。追跡の体験用ColabはREADMEのDemo Linksに掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
