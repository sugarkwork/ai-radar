---
name: "SuperMimic"
genre: "3d-motion"
url: "https://github.com/HybridRobotics/supermimic"
repo: "HybridRobotics/supermimic"
license: "Apache-2.0"
stars: 2242
language: "Python"
created: "2026-11-10"
updated: "2026-11-21"
forks: 196
open_issues: 29
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 22
size_kb: 891
archived: false
flags: ["unverified"]
risk_notes: "READMEでは依存パッケージのバージョン、対応OS、必要なGPU・CUDAの条件は特定されていません。実機での動作や学習効果は確認されていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120698675433263328"]
fetched_at: "2026-12-04T23:20:23.784464+00:00"
---

# SuperMimic

## 出来ること

- 微分可能な世界モデルを使って、人形ロボットの全身動作トラッカーを訓練します。READMEには、学習済みモデルを再生する手順もあります。

## 目的・背景

- READMEは、全身動作トラッカーを単一の微分可能な世界モデルで訓練するプロジェクトと説明しています。

## 依存関係

- READMEではmjlabを基盤として挙げ、セットアップ時にSuperMimicとHybridRobotics/mjlab_researchを兄弟ディレクトリとして取得する手順を示しています。依存バージョンは記載されていません。

## 実行条件

- READMEの訓練例はuvとCUDA_VISIBLE_DEVICESの指定を使います。対応OS、GPU・CUDAの必要条件やバージョンはREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、READMEの手順に従ってSuperMimicとmjlab_researchを取得します。タスクIDにSuperMimic-GenCoord-G1またはSuperMimic-MaxCoord-G1を指定してtrain.pyを実行し、学習済みモデルはplay.pyと--wandb-pathで再生します。

## 変更履歴

- 2026-12-04: 初回登録
