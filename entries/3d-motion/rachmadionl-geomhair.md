---
name: "GeomHair"
genre: "3d-motion"
url: "https://github.com/rachmadionl/GeomHair"
repo: "rachmadionl/GeomHair"
license: "unknown"
stars: 9
language: "Python"
created: "2026-06-02"
updated: "2026-06-02"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1033
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、バンドルされたCrestCODEの抽出器は第三者製で、MIT以外の条件が適用される可能性があると記載。実用上の再現性や動作は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132037824279163309"]
fetched_at: "2026-12-27T02:17:22.061990+00:00"
---

# GeomHair

## 出来ること

- 色のない3D頭部スキャンから、ストランド形式の髪型を再構成するパイプラインを提供する。READMEによると、前処理でスキャンの形状・向きの手掛かりを作り、学習済みストランド事前分布と拡散事前分布を使う最適化段階でストランドをフィットする。

## 目的・背景

- READMEは、入力をcolorless 3D head scanとし、前処理で髪メッシュ、3D/2D向き情報、特徴量などを作成してからストランド最適化を行う構成を説明している。

## 依存関係

- README記載の構成には、LevelSetUDF、LLaVA、LAVIS、TEED、NeuS、k-diffusionのサブモジュールが含まれる。LevelSetUDFのCUDA拡張のビルドと、ストランド・HAAR拡散の学習済み事前分布の取得も手順に含まれる。

## 実行条件

- READMEの開始手順はconda環境をenvironment.yamlから作成する。LevelSetUDF CUDA拡張のビルドが必要。入力データはケースごとの所定のディレクトリ構成で、scan.ply、FLAME関連ファイル、カメラパラメータ等を置く。CrestCODEのsetCurvatureは同梱済みバイナリだが、環境で動かない場合は再ビルドするよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：リポジトリをcloneし、`conda env create -n geomhair -f environment.yaml`、`conda activate geomhair`を実行。指定サブモジュールを`git submodule update --init ...`で初期化し、`submodules/LevelSetUDF`で`python setup.py build_ext --inplace`を実行する。学習済み事前分布は`pip install -U gdown`の後に`scripts/download_pretrained.sh`で取得。前処理は`scripts/run_preprocessing.sh <DATA_DIR> <CASE> --dataset meshy`、学習は`scripts/run_training.sh <DATA_ROOT> <CASE> --dataset meshy`で実行する。

## 変更履歴

- 2026-12-27: 初回登録
