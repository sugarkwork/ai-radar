---
name: "DeepSDF"
genre: "3d-motion"
url: "https://github.com/facebookresearch/DeepSDF"
repo: "facebookresearch/DeepSDF"
license: "MIT"
stars: 1560
language: "Python"
created: "2019-03-05"
updated: "2022-06-20"
forks: 279
open_issues: 62
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 329
archived: true
flags: ["unverified"]
risk_notes: "投稿文の部分観測からのshape completionは、README記載の現行リリースには実装されていません。READMEは論文掲載値と公開コードでの再現結果が異なり得ると説明しています。実用上の再現性は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137156540478185547"]
fetched_at: "2026-12-27T16:32:39.021362+00:00"
---

# DeepSDF

## 出来ること

- CVPR 2019論文「DeepSDF: Learning Continuous Signed Distance Functions for Shape Representation」の実装。READMEに記載された公開コードでは、メッシュの前処理、モデル学習、学習済みモデルからのメッシュ再構成、評価を行えます。投稿文は部分的な3Dサンプルからのshape completionを説明していますが、READMEによると現行リリースにshape completionのコードは含まれません。

## 目的・背景

- 3D形状表現の研究実装。データと実験のディレクトリ構成、設定ファイル、処理コマンドがREADMEに記載されています。

## 依存関係

- 前処理用C++コードのビルドにはCLI11、Pangolin、nanoflann、Eigen3が必要とREADMEに記載。Python側の追加依存関係は、提供されたREADME抜粋からは確認できません。

## 実行条件

- 前処理スクリプトはOpenGLコンテキストを必要とし、Pangolinで形状ごとに小さなウィンドウを開くとREADMEにあります。PangolinがEGL対応でビルドされている場合は、環境変数 `PANGOLIN_WINDOW_URI=headless://` でheadless renderingを有効にできます。READMEにはOSや対応Python版の明記はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 前処理用依存関係を用意し、リポジトリ直下で `mkdir build`、`cd build`、`cmake ..`、`make -j` を実行。
2. `preprocess_data.py` でデータを前処理。
3. `python train_deep_sdf.py -e <experiment_directory>` で学習。
4. `python reconstruct.py -e <experiment_directory>` でメッシュを再構成。
5. テスト用表面サンプルを用意し、`python evaluate.py -e <experiment_directory> -d <data_directory> --split <split_filename>` で評価。

READMEのコマンド例はShapeNet v2のsofaデータを使った学習・評価手順です。公開コードでの評価値は論文掲載値と異なる場合があるとREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
