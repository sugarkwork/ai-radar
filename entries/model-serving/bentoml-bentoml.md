---
name: "BentoML"
genre: "model-serving"
url: "https://github.com/bentoml/BentoML"
repo: "bentoml/BentoML"
license: "Apache-2.0"
stars: 9001
language: "Python"
created: "2019-04-02"
updated: "2026-12-10"
forks: 1114
open_issues: 371
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 103967
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138350407323660638"]
fetched_at: "2026-12-31T19:02:37.083633+00:00"
---

# BentoML

## 出来ること

- 公式READMEでは、PythonライブラリとしてAI/MLモデルの推論APIや複数モデルのサービングシステムを構築できると説明している。動的バッチ処理、モデル並列化、複数段パイプライン、複数モデル推論グラフのオーケストレーションを挙げ、DockerコンテナまたはKubernetesへのデプロイを案内している。これらはREADMEの機能説明であり、独立した性能評価ではない。

## 目的・背景

- 推論スクリプトをREST APIとして提供し、ローカルで開発・実行・デバッグした後、DockerまたはKubernetesでデプロイするためのフレームワーク。

## 依存関係

- READMEの例ではPython 3.9以上が必要。例の要約サービスをローカル実行する場合はPyTorchとTransformersを追加インストールする。

## 実行条件

- READMEの手順はPython環境での実行を前提とする。Dockerでコンテナ化する手順ではDockerが起動している必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -U bentoml` でインストールする。2. `service.py` に `@bentoml.service` と `@bentoml.api` を使ったサービスを定義する。3. ローカル実行では例に必要な `torch` と `transformers` をインストールし、`bentoml serve` を実行する。4. Dockerデプロイでは `bentoml build`、`bentoml containerize summarization:latest`、`docker run --rm -p 3000:3000 summarization:latest` の順に実行する。これは公式README掲載の手順で、ここでは実機での再現確認をしていない。

## 変更履歴

- 2026-12-31: 初回登録
