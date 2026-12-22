---
name: "OpenPose"
genre: "3d-motion"
url: "https://github.com/CMU-Perceptual-Computing-Lab/openpose"
repo: "CMU-Perceptual-Computing-Lab/openpose"
license: "unknown"
stars: 34673
language: "C++"
created: "2017-04-24"
updated: "2024-08-03"
forks: 8029
open_issues: 360
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 86496
archived: false
flags: ["unverified"]
risk_notes: "READMEは研究目的のオープンソースライブラリと説明していますが、添付README本文からライセンス条件を確認できません。実際の利用条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122328770023432700"]
fetched_at: "2026-12-22T02:30:58.924374+00:00"
---

# OpenPose

## 出来ること

- 公式READMEによると、画像・動画・ウェブカメラなどを入力として、複数人の身体・足・手・顔の2Dキーポイントをリアルタイムに検出できます。複数視点からの3D三角測量、カメラ校正、単一人物トラッキングにも対応すると説明されています。

## 目的・背景

- 人の身体各部のキーポイント検出を行うライブラリです。READMEは研究目的のオープンソースライブラリと説明しています。

## 依存関係

- READMEにはCUDA対応のNvidia GPU、OpenCL対応のAMD GPU、およびCPUのみの版があると記載されています。個別のビルド依存関係はここでは確認できません。

## 実行条件

- README記載の対応OSはUbuntu 20/18/16/14、Windows 10/8、Mac OSX、Nvidia TX2です。Windowsポータブル版またはソースからのビルドが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Ubuntuで `./build/examples/openpose/openpose.bin` を実行します。動画に顔・手の検出を有効にしてJSON出力する例は `./build/examples/openpose/openpose.bin --video examples/media/video.avi --face --hand --write_json output_json_folder/` です。

## 変更履歴

- 2026-12-22: 初回登録
