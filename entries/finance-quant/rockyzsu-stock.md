---
name: "stock"
genre: "finance-quant"
url: "https://github.com/Rockyzsu/stock"
repo: "Rockyzsu/stock"
license: "BSD-3-Clause"
stars: 9228
language: "Python"
created: "2016-04-04"
updated: "2026-04-17"
forks: 1699
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11334
archived: false
flags: ["unverified"]
risk_notes: "READMEは2022-12-08時点でコードを再構築中と説明しており、ディレクトリ構成が記載と異なる可能性がある。券商APIの利用条件・手数料・入金額や、実取引での成績はREADMEの記述を独立確認していない。投稿文の「30日で習得」や2026年の更新状況は、READMEでは確認できない。README記載のコードや戦略の実用性・再現性は未確認。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/Meigance/status/2130287780676743537"]
fetched_at: "2026-12-08T13:52:04.519244+00:00"
---

# stock

## 出来ること

- READMEには、株式・基金データの収集と分析、K線パターン認識、機械学習予測、選株、ニュース情報の保存、戦略検証、模擬取引記録、相場監視などのコードが紹介されています。券商の自動注文インターフェースについても案内がありますが、利用条件や記載された費用はREADME上の説明です。

## 目的・背景

- READMEは、作者が量的取引の経験をコードにして共有するプロジェクトと説明しています。README記載の戦略や機能の成績・有効性は独立に検証されていません。

## 依存関係

- READMEの設定例ではMySQL、MongoDBの接続情報を設定する方法を説明し、MySQL接続例にSQLAlchemy、PyMySQL、MongoDB接続例にPyMongoまたはMotorを記載しています。各コードを実行する際に必要な依存関係の全体はREADMEから確認できません。

## 実行条件

- READMEは、使用するプロジェクトに応じてconfigure/sample_config.jsonをconfigure/config.jsonに変更し、必要な場合にMySQLやMongoDBの接続情報を設定する手順を示しています。2022-12-08時点でコードを再構築中であり、ディレクトリ構成が説明と異なる可能性があるとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象プロジェクトでデータベース接続が必要か確認する。2. 必要な場合、configure/sample_config.jsonをconfigure/config.jsonに変更し、利用するデータベースのユーザー名・パスワードなどを設定する。3. READMEにある分析・データ収集・戦略検証などのコードを参照する。実行結果や取引成績は未確認です。

## 変更履歴

- 2026-12-08: 初回登録
