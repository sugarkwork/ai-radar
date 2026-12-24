---
name: "ImgEval"
genre: "eval"
url: "https://github.com/SHI-Labs/ImgEval"
repo: "SHI-Labs/ImgEval"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-12-09"
updated: "2026-12-22"
forks: 0
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 622
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/JialuoLi1007/status/2133826440701620252"]
fetched_at: "2026-12-24T08:29:26.281097+00:00"
---

# ImgEval

## 出来ること

- READMEによると、テキスト画像生成と画像編集モデルを共通インターフェースで実行し、ベンチマークと評価器を組み合わせてスコアを出せます。README記載の内蔵構成はモデル49種、ベンチマーク17種、報酬評価バックエンド9種。独自のモデル・ベンチマーク・評価器はプラグインとして追加できると説明されています。

## 目的・背景

- モデルごとに推論コード、ベンチマークごとにプロンプトや採点処理が分かれている評価環境を、共通設定と実行コマンドで扱うことを目的としています。公式ベンチマーク実装との採点一致や再現性についてはREADMEの説明であり、ここでは独立検証していません。

## 依存関係

- README記載のテスト済み構成はPython 3.12、Linux x86_64、CUDA 13向けの依存関係固定ファイルを使用し、PyTorch 2.11、vLLM 0.26、Transformers 5.19、Diffusers 0.43などを含みます。HPSv3とImageRewardには追加インストールが必要です。アダプターによって外部リポジトリの取得やCPUオフロードが必要な場合があります。

## 実行条件

- READMEの手順はリポジトリをcloneし、`python -m pip install -e . -c constraints-gpu-py312.txt`を実行してから、YAML設定を用意し`img_eval my_run.yaml`を実行するものです。固定依存関係はPython 3.12、Linux x86_64向けと記載されています。Python 3.11では通常のpipインストールを案内していますが、flash-attnを必要とする一部アダプターは利用できないとREADMEにあります。CUDA 12環境向けの別インストール手順もREADMEに掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、YAMLの`generation`、`general`、`evaluation`各セクションでモデル、実行設定、ベンチマークと評価器を指定し、`img_eval my_run.yaml`を実行します。実行後は生成画像、評価結果、設定やseedなどを記録するmanifestを含むrun bundleを出力するとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録
