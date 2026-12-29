---
name: "Sketch2Model"
genre: "3d-motion"
url: "https://github.com/bennyguo/sketch2model"
flags: ["unverified"]
risk_notes: "README記載の学習データ、事前学習済み重み、推論の実行結果は個別に確認していません。記載された手順の実用性と再現性は未確認です。"
repo: "bennyguo/sketch2model"
stars: 66
forks: 13
open_issues: 6
size_kb: 2161
language: "Python"
created: "2021-06-15"
updated: "2021-12-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137556679143354627"]
fetched_at: "2026-12-29T03:59:58.569361+00:00"
---

# Sketch2Model

## 出来ること

- 単一のスケッチ画像から3Dメッシュを生成する推論用コードです。視点を推定する方法と、仰角・方位角を指定する方法がREADMEに記載されています。README記載の対応クラスは飛行機、ベンチ、キャビネット、自動車、椅子、ディスプレイ、ランプ、スピーカー、ライフル、ソファ、テーブル、電話、水上船です。

## 目的・背景

- CVPR 2021発表論文「Sketch2Model: View-Aware 3D Modeling from Single Free-Hand Sketches」の公式PyTorch実装です。READMEでは、ビューを考慮した単一フリーハンドスケッチからの3Dモデリング手法として説明されています。

## 依存関係

- README記載の要件はPython 3.6以上、PyTorch 1.5以上、`requirements.txt`の依存パッケージ、およびSoft Rasterizerのビルドとインストールです。

## 実行条件

- 推論入力は黒背景に白い線のスケッチ画像です。README記載の視点指定範囲は仰角[-20, 40]、方位角[-180, 180]です。推論には実験名とクラスIDを指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係をインストールし、Soft Rasterizerをビルドした後、学習済み重みを`checkpoints/`に配置します。視点推定で実行する例は `python infer.py --name [experiment name] --class_id [class id] --image_path [path/to/sketch]`。視点を指定する場合は末尾に `--view [elevation] [azimuth]` を加えます。

## 変更履歴

- 2026-12-29: 初回登録
