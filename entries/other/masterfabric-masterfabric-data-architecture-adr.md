---
name: "MasterFabric Data Architecture"
genre: "other"
url: "https://github.com/masterfabric/masterfabric-data-architecture-adr"
repo: "masterfabric/masterfabric-data-architecture-adr"
license: "unknown"
stars: 1
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 59
size_kb: 3460
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:16:41.408530+00:00"
---

# MasterFabric Data Architecture

## 出来ること

- READMEは、モバイル事業者向けの参照データ・AI基盤を、lakehouse、streaming、MLOps、オンプレLLM、LLM servingなど8つのラボと結び付けて説明する。全体構成図、C4図、13件のADR、測定値に基づくコストモデル、Cloudera対応表を収録し、各ラボのREADMEにある104件の数値を固定コミットで照合するチェッカーを案内している。

## 目的・背景

- 各設計判断を、それを実装・測定したラボと対応付け、基盤全体の構成と判断根拠を追えるようにするリファレンス資料として説明されている。READMEはラボのデータを合成データと記載している。

## 依存関係

- READMEの概要ではKafka、FlinkまたはSpark、Iceberg、REST catalog、S3、Trino、Airflow、MLflow、Feast、llama.cppまたはvLLM、pgvectorなどを基盤の要素として挙げている。リポジトリ自体の依存パッケージ一覧は、提供されたREADME本文から確認できない。

## 実行条件

- READMEに記載された確認コマンドは `make check`。GitHubの固定コミットを参照して104件の主張を検証すると説明されている。実行環境や必要な依存関係の詳細は、提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の確認コマンドは `make check`。出力例として `104/104 claims verified (GitHub at pinned commits)` が示されている。これはREADME上の記載で、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
