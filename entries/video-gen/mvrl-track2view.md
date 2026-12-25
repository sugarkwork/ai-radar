---
name: "Track2View"
genre: "video-gen"
url: "https://github.com/mvrl/Track2View"
repo: "mvrl/Track2View"
flags: ["unverified"]
risk_notes: "対応OSと最低VRAMは取得済みREADMEでは不明。画質・カメラ精度の改善率は著者による評価で、独立検証は未確認。"
stars: 13
forks: 0
open_issues: 1
size_kb: 20357
language: "Python"
created: "2026-01-07"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136146635457433858"]
fetched_at: "2026-12-25T04:53:19.826659+00:00"
---

# Track2View

## 出来ること

- 既存動画を指定したカメラ軌道に沿って再生成する。元視点と目標視点に投影した同じ3D点の軌跡を動画拡散モデルの条件に使う。著者は視点間の同期とカメラ精度の改善を報告している。

## 目的・背景

- 視点変更時に元動画の外観と動きを保つため、フレームをまたぐ3D点の対応を明示的に与える。

## 依存関係

- Python 3.10、PyTorch 2.7.0、CUDA 12.xでテスト。Wan2.1-T2V-1.3BとTrack2Viewチェックポイントを使用する。推論には元動画と対応するsource.npz、target_*.npzが必要。付属デモには軌跡があり、別リポジトリの3D点トラッカーを導入せずに利用できる。

## 実行条件

- 著者のテスト環境はH100 / A100 GPU。ベースモデルは約17 GB、Track2Viewチェックポイントは437 MB。学習例は4 GPU、潜在表現の事前計算例は8 GPUを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリを取得し、condaでPython 3.10環境を作成する。pip install -r requirements.txt と pip install -e . を実行する。python download_wan2.1.py でベースモデルを取得し、huggingface-cli download MVRL/Track2View track2view.pth --local-dir models/Track2View でチェックポイントを配置する。付属のdemo/cybertruckを使い、inference.pyに動画とsource/targetのNPZを指定する。取得済みREADMEは推論コマンドの途中で切れているため、全引数は確認できない。

## 変更履歴

- 2026-12-25: 初回登録
