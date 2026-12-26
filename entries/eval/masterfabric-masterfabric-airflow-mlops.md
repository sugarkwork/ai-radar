---
name: "MasterFabric · Airflow MLOps"
genre: "eval"
url: "https://github.com/masterfabric/masterfabric-airflow-mlops"
repo: "masterfabric/masterfabric-airflow-mlops"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 64
size_kb: 4506
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行結果・性能値は作者の報告で、独立した再現性は未確認。README抜粋にライセンスの記載がないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:15:55.734853+00:00"
---

# MasterFabric · Airflow MLOps

## 出来ること

- Airflowによる月次解約予測パイプラインを題材に、11項目のデータ品質ゲート、PSIによる特徴量ドリフト確認、再学習判断、MLflowへのモデル登録とchampion alias更新、FastAPIによるalias追従配信、カナリア評価とロールバックを扱う。Feastのpoint-in-time学習特徴量とオンライン特徴量、Evidentlyの監視レポートも構成に含む。

## 目的・背景

- テストデータ上の指標だけでなく、遅れて到着するラベル、壊れた入力データ、再学習後モデルの比較、バッチとオンライン配信のモデル整合、ロールバックを含めた運用ライフサイクルを検討するためのラボ。READMEは12か月分の合成データを使ったシミュレーションとして説明している。

## 依存関係

- README記載: Apache Airflow 2.10.5、MLflow 2.22.0、PostgreSQL 16、RustFS 1.0.6、scikit-learn 1.6.1、FastAPI 0.115（Python 3.12）、Feast 0.68.0、Evidently 0.7.23。FeastのオンラインストアにValkey 8.1を使用。

## 実行条件

- READMEの測定環境はApple M4 Pro（24 GB）、DockerをColima経由で使用（6 vCPU、10 GB）。この記載は作者報告で、他環境での実行条件や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはQuickstartおよびWalkthroughへの案内があるが、提供されたREADME本文が途中で切れており、具体的な起動コマンドは確認できない。

## 変更履歴

- 2026-12-26: 初回登録
