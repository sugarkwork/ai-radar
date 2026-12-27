---
name: "Reladomo"
genre: "finance-quant"
url: "https://github.com/goldmansachs/reladomo"
repo: "goldmansachs/reladomo"
license: "Apache-2.0"
stars: 404
language: "Java"
created: "2016-09-12"
updated: "2026-09-20"
forks: 108
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10901
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:45:41.076249+00:00"
---

# Reladomo

## 出来ること

- Java向けORMフレームワーク。オブジェクトと関係をモデル化し、オブジェクトグラフの取得・検索・更新を行える。ビジネス日付と処理日付を扱う双時点データ、変更履歴の保持、過去時点の状態を問うas-of検索、複数スキーマ対応などをREADMEが説明している。

## 目的・背景

- データベースのレコードについて、業務上有効だった期間とシステムに記録された期間の両方を扱い、変更履歴や過去時点の状態を管理するためのORM。READMEは、前四半期末時点のオブジェクト状態を問い合わせる例を挙げている。

## 依存関係

- サンプルプロジェクトのビルドにはMavenまたはGradleのインストールが必要とREADMEに記載。対応データベースとしてSybase（ASE・IQ）、DB2、Oracle、Postgres、MS-SQL、H2、Derby、genericが列挙されている。

## 実行条件

- READMEのサンプル手順は、リポジトリをcloneしてsamples/reladomo-sample-simpleへ移動し、Mavenならmvn clean install、Gradleならgradle clean buildを実行する。ビルド後、src/main/java/sample/HelloReladomoAppを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：git clone https://github.com/goldmansachs/reladomo.git を実行し、cd samples/reladomo-sample-simple へ移動。Mavenを使う場合はmvn clean install、Gradleを使う場合はgradle clean buildを実行し、ビルド成功後にsrc/main/java/sample/HelloReladomoAppを実行する。

## 変更履歴

- 2026-12-27: 初回登録
