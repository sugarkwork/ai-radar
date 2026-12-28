---
name: "Robotics Transformer (RT-1)"
genre: "other"
url: "https://github.com/google-research/robotics_transformer"
repo: "google-research/robotics_transformer"
license: "Apache-2.0"
stars: 1745
language: "Python"
created: "2022-12-05"
updated: "2024-01-31"
forks: 207
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 47626
archived: true
flags: ["unverified"]
risk_notes: "READMEは本リポジトリをGoogleが公式サポートする製品ではないと明記している。投稿の一覧説明とこのリポジトリの個別対応関係は、提供された抜粋から確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2137285248333557829"]
fetched_at: "2026-12-28T09:49:49.881959+00:00"
---

# Robotics Transformer (RT-1)

## 出来ること

- RT-1の実行用コードとアーティファクトを収録。READMEは、EfficientNetベースの画像トークナイザー、入力トークンを圧縮するTokenLearner、エンドツーエンドのロボット制御用Transformer、テスト用ユーティリティを挙げている。

## 目的・背景

- READMEによると、RT-1またはRobotics Transformerを実行するためのコードとアーティファクトをまとめたリポジトリ。READMEはGoogleの公式サポート製品ではないと明記している。

## 依存関係

- README記載の導入手順は、リポジトリのrequirements.txtをpipでインストールする。個別の依存パッケージ一覧は添付READMEにない。

## 実行条件

- READMEはPythonによるrequirements.txtのインストールとテスト実行を案内し、RT-1のテストにはBazelを使う手順も示す。必要なPython・BazelのバージョンやOSはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は、リポジトリをcloneし、`pip install -r robotics_transformer/requirements.txt`を実行してから`python -m robotics_transformer.tokenizers.action_tokenizer.test`を実行する。RT-1のテストはclone後にリポジトリへ移動し、`bazel test ...`を実行する。学習済みチェックポイントとして700タスク学習、EDRとKukaの共同学習、シミュレーションと実データの共同学習の3種をREADMEが挙げ、TensorFlow SavedModel形式と説明している。

## 変更履歴

- 2026-12-28: 初回登録
