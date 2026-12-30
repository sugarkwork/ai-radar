---
name: "Neural RGB-D Surface Reconstruction"
genre: "3d-motion"
url: "https://github.com/dazinovic/neural-rgbd-surface-reconstruction"
repo: "dazinovic/neural-rgbd-surface-reconstruction"
license: "unknown"
stars: 634
language: "Python"
created: "2021-04-07"
updated: "2025-08-04"
forks: 57
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 30046
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立に実行確認していません。コードのライセンスはGitHub APIで不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138032312969580738"]
fetched_at: "2026-12-30T19:27:34.311576+00:00"
---

# Neural RGB-D Surface Reconstruction

## 出来ること

- 論文「Neural RGB-D Surface Reconstruction」のコードを公開するリポジトリです。READMEは、暗黙的な表面表現とニューラル放射場を組み合わせた3D再構成手法と説明しています。RGB画像と深度画像を使い、最適化を実行できます。

## 目的・背景

- CVPR 2022論文の実装です。READMEによると、入力データにはRGB画像、深度画像、焦点距離、最適化に使うカメラ姿勢を用意します。深度は`depth_filtered`フォルダから読み込まれ、raw depthでも動作するものの結果はやや劣化すると記載されています。

## 依存関係

- READMEは`environment.yaml`からConda環境を作成し、外部のNumpyMarchingCubesを同じ環境へインストールする手順を示しています。

## 実行条件

- PythonとCondaを使う実行手順がREADMEにあります。入力データはREADME記載のディレクトリ構造に合わせる必要があります。ScanNetデータでは、ScanNetと異なるOpenGL座標系へカメラ姿勢を変換するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `conda env create -f environment.yaml`、`conda activate neural_rgbd`を実行し、`external/NumpyMarchingCubes`で`python setup.py install`を実行します。データを所定の形式で配置した後、`python optimize.py --config configs/<config_file>.txt`で最適化を実行します。

## 変更履歴

- 2026-12-30: 初回登録
