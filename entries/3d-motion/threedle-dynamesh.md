---
name: "DynaMesh: Dynamic 3D Texture Generation"
genre: "3d-motion"
url: "https://github.com/threedle/dynamesh"
repo: "threedle/dynamesh"
license: "MIT"
stars: 10
language: "Python"
created: "2026-09-09"
updated: "2026-10-06"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 182660
archived: false
flags: ["unverified"]
risk_notes: "独自の形状と動画でアダプターを学習するには、README記載のゲート付きモデルへのアクセスが必要です。導入はGPUとCUDAを前提とし、READMEでは学習に21.2 GB、推論に約12.7 GBのGPUメモリを要したとしています（NVIDIA A40での測定）。デモ用キャッシュでゲート付きモデルを避けられるのは同梱デモの実行に限られます。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131652775486398783"]
fetched_at: "2026-12-27T11:46:47.996152+00:00"
---

# DynaMesh: Dynamic 3D Texture Generation

## 出来ること

- テクスチャのない形状と効果を説明するテキストプロンプトから、形状を固定したまま時間変化する外観を生成する手法です。READMEの説明では、メッシュを一度エンコードし、各フレームのテクスチャを出力します。

## 目的・背景

- READMEによると、動画の各フレームを個別に画像から3Dへ変換すると、時間的一貫性がなく、ちらつきや効果の細部の損失、フレームごとに異なるメッシュが生じます。DynaMeshは、メッシュのレンダーとプロンプトを条件に動画モデルで参照動画を作り、凍結したTRELLIS.2生成器に時間窓でブレンドしたフレーム条件を与え、形状ごとに適合させた低ランクアダプターで細部を補う構成だと説明されています。

## 依存関係

- READMEには、Python 3.10.20のconda環境と `install_environment.sh` によるパッケージ導入手順があります。TRELLIS.2の `trellis2` パッケージが同梱され、`nvdiffrast`、`spconv`、TRELLIS.2の `flex_gemm` はコンパイル拡張と記載されています。

## 実行条件

- READMEではGPUとCUDAを前提とし、学習は21.2 GB、推論（`bake.py`／`render.py`／`export.py`）は約12.7 GBのGPUメモリを要したとしています。どちらもNVIDIA A40での測定で、24 GB以上のカードなら両方をカバーすると記載されています。初回利用ではHugging Faceから重みを取得します。独自入力で実行するには、手動承認が必要な `facebook/dinov3-vitl16-pretrain-lvd1689m` へのアクセスと、`briaai/RMBG-2.0` の規約同意が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモ手順：リポジトリを取得し、Python 3.10.20のconda環境を作成・有効化して `sh ./install_environment.sh` を実行します。デモ素材と設定を用意した後、`python bake.py --run ./demo/spot_lava/run --frames 1-150 --arm adapted` でフレームごとのテクスチャを生成します。ゲート付きモデルを読み込まずにデモを試す場合は、demo-v1の `cond_cache.pt` を設定ファイルの隣に置き、`--cond-cache ./demo/spot_lava/run/cond_cache.pt` を追加します。結果のターンテーブルは `python render.py --run ./demo/spot_lava/run --sweep both --turns 0 --n-frames 150`、GLBとPLYへの書き出しは `python export.py --run ./demo/spot_lava/run --frames 1-150` と記載されています。

## 変更履歴

- 2026-12-27: 初回登録
