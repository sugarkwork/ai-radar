---
name: "Street Gaussians"
genre: "3d-motion"
url: "https://github.com/zju3dv/street_gaussians"
repo: "zju3dv/street_gaussians"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEでは独自データセット準備はTODO。ライセンスの記載をREADMEで確認できず、利用条件は不明。作者が示す手順であり、ここでは実用性や再現性を独立検証していない。 GitHub APIでライセンスを確認できていません。"
stars: 1433
forks: 106
open_issues: 66
size_kb: 22944
language: "Python"
created: "2023-12-27"
updated: "2026-09-15"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136862101092393399"]
fetched_at: "2026-12-26T21:00:18.726220+00:00"
---

# Street Gaussians

## 出来ること

- Gaussian Splattingを用いて動的な都市シーンを再構成し、評価用または軌跡に沿ったレンダリングを行う研究実装。READMEにはWaymo Open Dataset向けのデータ前処理、学習、レンダリング、SIBR_viewers向けのフレーム書き出し手順がある。

## 目的・背景

- 論文「Street Gaussians: Modeling Dynamic Urban Scenes with Gaussian Splatting」の実装。READMEはECCV 2024掲載と記載している。

## 依存関係

- README記載の環境はPython 3.8、PyTorch 1.13.1+cu116、torchvision 0.14.1+cu116、torchaudio 0.13.1。requirements.txtと、diff-gaussian-rasterization、simple-knn、simple-waymo-open-dataset-readerの各サブモジュールをインストールする。空マスク生成ではGroundingDINOの導入とSAMチェックポイントも必要。

## 実行条件

- READMEに示されたPyTorch導入例はCUDA 11.6向け。データ準備手順はWaymo Open Datasetを前提とし、例示シーンを使えばデータ取得と一部準備を省略できると記載されている。一般シーケンスにはdefault.yamlを使い、必要に応じてパラメータ調整を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例示手順: リポジトリをcloneし、Python 3.8のconda環境とREADME記載のPyTorch・依存関係を導入する。README掲載の例示シーンを用意し、waymo_converter.pyで前処理した後、configsの設定を指定してtrain.pyを実行し、render.pyでevaluateまたはtrajectoryモードを指定してレンダリングする。

## 変更履歴

- 2026-12-26: 初回登録
