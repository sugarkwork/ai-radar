---
name: "DiffMat"
genre: "3d-motion"
url: "https://github.com/mit-gfx/diffmat"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスと利用条件は、添付READMEおよび取得済み情報からは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "mit-gfx/diffmat"
stars: 154
forks: 17
open_issues: 0
size_kb: 1339
language: "Python"
created: "2022-07-03"
updated: "2025-01-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137858918785376618"]
fetched_at: "2026-12-29T17:05:43.957019+00:00"
---

# DiffMat

## 出来ること

- Substanceの.sbsマテリアルを微分可能な計算グラフに変換し、入力画像の見た目に合わせてノードパラメータを最適化する。連続値と離散値の混合最適化、連続パラメータのサンプリングにも対応する。READMEには最適化後のSBSファイルと、base color、normal、roughness、metallicなどのマップを含む出力構成が記載されている。

## 目的・背景

- PyTorchの自動微分を使い、Adobe Substance 3D Designerの手続き型マテリアルのグラフを扱うライブラリ。READMEは、携帯電話のフラッシュ写真などを目標画像とする用途を説明している。

## 依存関係

- Python 3.7以上、PyTorch 1.11.0以上、Torchvision 0.12.0以上、Taichi 1.3.0以上、NumPy、SciPy、pandas、imageio、pyyaml、setuptools。未対応ノードの出力テクスチャを事前生成するため、Substance 3D DesignerまたはSubstance 3D Automation Toolkitのsbscookerとsbsrenderを使う。

## 実行条件

- Substance側のツールは既定のインストール先から自動検出され、カスタムの場所は-tで指定する。PyTorch対応GPUがないシステムでは-cを指定してCPUを使う。対応OSの範囲は添付READMEからは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順ではリポジトリを取得し、conda env create -f environment.ymlとconda activate diffmatで環境を用意して、リポジトリのルートでpip install .を実行する。Substance側のツールを用意したうえでtestディレクトリに移り、python test_optimizer.py [PATH_TO_SBS_FILE] [OPTIONS]を使う。画像入力などの詳細なオプションはpython test_optimizer.py -hで確認する。実用性と手順の再現性は未検証。

## 変更履歴

- 2026-12-29: 初回登録
