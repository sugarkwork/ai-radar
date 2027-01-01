---
name: "Isaac ROS Visual SLAM"
genre: "other"
url: "https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam"
repo: "NVIDIA-ISAAC-ROS/isaac_ros_visual_slam"
license: "Apache-2.0"
stars: 1519
language: "C++"
created: "2021-10-13"
updated: "2026-12-22"
forks: 213
open_issues: 77
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 4
size_kb: 394
archived: false
flags: ["unverified"]
risk_notes: "READMEのKITTI比較値と「best-in-class」の評価はNVIDIAによる記載で、独立した再測定はしていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137852627082007018"]
fetched_at: "2027-01-01T11:46:52.631878+00:00"
---

# Isaac ROS Visual SLAM

## 出来ること

- ステレオカメラ映像と任意のIMUを使い、ROS 2ロボット向けに視覚・慣性オドメトリとSLAMによる自己位置推定・マッピングを行う。READMEでは、GPUでキーポイント検出・照合を高速化し、既知エリアの再認識によるループ閉じ込みで地図推定の不確かさを減らすと説明している。

## 目的・背景

- GPSが使えない屋内や、GPSが途切れる場所で、ロボットの開始位置からの移動を推定するための視覚ベースのオドメトリを提供する。READMEは、画像内の特徴点が少ない環境では視覚追跡が難しく、特徴点が不足する場合にIMUの動きを用いるVIOが推定を補うと説明している。特徴点がほとんどない場面など、センサー方式ごとの制約もあるため、異なる方式のオドメトリを組み合わせる考え方を紹介している。

## 依存関係

- READMEに明記された入力は1台以上のステレオカメラで、IMUは任意。ROS 2向けパッケージとして説明されている。追加の依存パッケージ一覧はこのREADME本文では確認できない。

## 実行条件

- READMEはGPUアクセラレーションによるリアルタイム・低遅延処理を説明している。比較表にはJetson AGX Xavier（aarch64）での測定値を掲載。必要なROS 2版、対応GPUの一覧、その他の実行条件はこのREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから参照されている公式Isaac ROS Visual SLAMドキュメントの`isaac_ros_cuvslam` Quickstartを起点にする。README本文には具体的なコマンドやセットアップ手順は掲載されていない。

## 変更履歴

- 2027-01-01: 初回登録
