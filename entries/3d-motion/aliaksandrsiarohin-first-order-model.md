---
name: "First Order Motion Model for Image Animation"
genre: "3d-motion"
url: "https://github.com/AliaksandrSiarohin/first-order-model"
repo: "AliaksandrSiarohin/first-order-model"
stars: 14983
forks: 3226
open_issues: 319
size_kb: 73923
language: "Jupyter Notebook"
created: "2019-12-11"
updated: "2024-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:48:32.379399+00:00"
---

# First Order Motion Model for Image Animation

## 出来ること

- ソース画像の対象に、駆動動画の動きを転写して動画を生成する。READMEではVoxCeleb、Fashion、MGIFの例と、絶対座標・相対座標によるアニメーションを紹介している。相対座標方式では、駆動動画の先頭フレームとソース画像の対象が同じポーズであることを要求する。

## 目的・背景

- 画像内の対象を別の動画の動きでアニメーション化する研究実装。READMEによると、各タスクに対して別々のネットワークを学習している。

## 依存関係

- Python 3を使用し、requirements.txtから依存関係を導入する。切り抜き候補の生成にはface-alignmentとffmpegを使用する。Docker方式ではDocker 19.03以降とnvidia-dockerが必要。

## 実行条件

- 対象データに対応するYAML設定と学習済みチェックポイントを用意する。ソース画像と駆動動画は事前に切り抜く。Linux向けDocker手順も記載されている。READMEにネイティブWindowsでの対応条件の明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`pip install -r requirements.txt` を実行する。
2. READMEのチェックポイント配布先から対象に合う重みを取得し、切り抜いた画像と動画を用意する。
3. `python demo.py --config config/dataset_name.yaml --driving_video path/to/driving --source_image path/to/source --checkpoint path/to/checkpoint --relative --adapt_scale` を実行する。READMEでは出力先を `result.mp4` としている。

## 変更履歴

- 2026-12-23: 初回登録
