---
name: "Afterfield"
genre: "3d-motion"
url: "https://github.com/Sixxxb/Afterfield"
repo: "Sixxxb/Afterfield"
stars: 65
forks: 7
open_issues: 0
size_kb: 146234
language: "Swift"
created: "2026-12-08"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133932798448710072"]
fetched_at: "2026-12-23T10:29:03.067839+00:00"
---

# Afterfield

## 出来ること

- LiDARとARKitを利用して室内のGaussianマップを逐次構築する。Orbit、Walk、Playでシーンを探索でき、3DGS PLYまたは学習用データセットを書き出せる。作者によると、追跡・学習・描画は端末内で動作する。鏡、光沢面、黒い面などの再現には制約がある。

## 目的・背景

- 撮影中に室内の3Dマップを学習・表示するための実装。ARKitの姿勢推定、LiDARによるループ閉合、Metalによる微分可能な描画と最適化を組み合わせる。READMEの性能値は作者の測定報告であり、訓練ビューでの評価条件も記載されている。

## 依存関係

- Swift、Metal、ARKit、MetalKit、SwiftUI、Vision、AVFoundation、Core Imageを使用する。READMEではサードパーティーパッケージは不要とされている。

## 実行条件

- READMEの対応条件はiOS 17以降およびLiDAR搭載iPhone。Mac用の再生・評価ツールも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリのSplatSLAMを参照し、対応するLiDAR搭載iPhoneでアプリをビルドする。Start scanで撮影を開始し、カメラ画面を長押ししてマップを表示する。PLYまたはデータセットの書き出しに対応する。具体的なビルド操作は提供されたREADME部分では確認できない。

## 変更履歴

- 2026-12-23: 初回登録
