---
name: "PanDWM: Panoramic 4D Driving World Models"
genre: "video-gen"
url: "https://github.com/AIGeeksGroup/PanDWM"
repo: "AIGeeksGroup/PanDWM"
license: "MIT"
stars: 18
language: "Python"
created: "2026-07-19"
updated: "2026-11-29"
forks: 0
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 29
size_kb: 482364
archived: false
flags: ["unverified"]
risk_notes: "READMEは論文結果を再現したコードと説明しているが、記載された速度・品質は著者の評価報告であり、独立実測ではない。実行にはnuScenes等のデータ、複数のチェックポイント、指定環境、SLURM向け設定が必要。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123317855278002553"]
fetched_at: "2026-12-24T21:27:19.246858+00:00"
---

# PanDWM: Panoramic 4D Driving World Models

## 出来ること

- 6台のピンホールカメラ映像を、重なりを持つ2分割の単一360°パノラマ帯にまとめて生成する。各ウィンドウは履歴3フレームと生成対象16フレームで構成され、4ステップのstudentモデルで因果的に生成する。別段階のGaussian liftingでは、校正済みカメラ光線に沿って各フレームを3D Gaussianに変換し、近隣フレームのstatic Gaussianを加えた4D表現を構築する。READMEはレンダリング視点を横方向にずらすrender refinerも記載している。nuScenes検証セットでのFID/FVDと処理時間は著者の報告値。

## 目的・背景

- 複数の車載カメラを別々の動画として扱う際に生じる視点間の整合性の課題に対し、カメラ境界を画像内部に置く単一パノラマ表現を用いる研究。リポジトリは論文結果を生成したコードとして公開され、学習、生成、Gaussian構築、評価の設定とジョブスクリプトを含む。

## 依存関係

- README記載の実験環境はPython 3.12、PyTorch 2.7.1（CUDA 12.8）、torchvision 0.22.1、diffusers 0.31.0、transformers 4.57.1、accelerate 1.4.0、torchmetrics 1.6.0、timm 1.0.15、einops 0.8.2、av 14.2.0、numpy 2.1.2。Gaussian関連ジョブではgsplat 1.5.3とDepth Anything 3のソースツリーも使用し、残りのOpenDWM依存関係はrequirements.txtに記載とされる。

## 実行条件

- README記載の論文実験ではstudent学習に1ノード8 GPU、生成とGaussian評価に配列タスクごとに1 GPUを使用。スクリプト内の/pandwm_root等のプレースホルダーとSLURMのアカウント・partition・qosを環境に合わせて設定する必要がある。nuScenes由来のパノラマ・条件データ、12 Hz indexファイル、公開チェックポイント等を用意する手順がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのEnvironment SetupとData Preparationに従い、指定バージョンの依存関係、nuScenes関連データ、モデルチェックポイントを用意する。スクリプトと設定にある/pandwm_rootおよび/pandwm_home系のパスやSLURM設定を環境に合わせて置換し、目的に応じて生成・Gaussian評価用のジョブスクリプトを実行する。READMEのRepository Layoutとdocs/reproduce.mdが、各結果のエントリーポイント案内として示されている。

## 変更履歴

- 2026-12-24: 初回登録
