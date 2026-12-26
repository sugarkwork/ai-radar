---
name: "MasterFabric · Lakehouse Lab"
genre: "other"
url: "https://github.com/masterfabric/masterfabric-lakehouse-lab"
repo: "masterfabric/masterfabric-lakehouse-lab"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-20"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 51
size_kb: 5038
archived: false
flags: ["unverified"]
risk_notes: "READMEの実測値・機能説明はリポジトリ作者による記載で、独立した実機検証はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:15:13.208187+00:00"
---

# MasterFabric · Lakehouse Lab

## 出来ること

- 合成通信事業者データをlandingし、Apache Sparkでbronze・silver・goldの各層に処理してApache Icebergテーブルへ保存し、TrinoからSQLで参照するlakehouse環境を構築する。READMEでは、重複や遅延レコードのMERGE処理、品質ゲート、スキーマ・パーティション進化、time travel、小ファイルのcompactionとsnapshot expiryなどを扱うと説明している。

## 目的・背景

- 単純なCSV取り込みで終わる例では扱われにくい、再送レコード、遅着ファイル、訂正フィード、データ品質、MERGEの反復による小ファイル問題を含め、lakehouseの処理例を一台のラップトップで動かすことを目的としている。

## 依存関係

- README記載の構成は Spark 3.5.5、Apache Iceberg 1.8.1、Trino 475、RustFS（S3 API）、Iceberg REST catalog。品質検査にGreat Expectations、lineageの任意構成にMarquezとOpenLineageを使用する。

## 実行条件

- README記載の要件はDockerとCompose v2、GNU make、空きディスク約10 GB。ホスト側の任意ツールにはPython 3.10以上を使用する。macOSではDocker DesktopまたはColimaが例示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartは、`git clone https://github.com/masterfabric/masterfabric-lakehouse-lab.git`、`cd masterfabric-lakehouse-lab`、`make up`、`make pipeline`、`make demos`の順。続けて`make gold quality`、`make scala`、`make test`を実行する手順も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
