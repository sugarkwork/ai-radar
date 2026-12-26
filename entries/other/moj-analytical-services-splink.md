---
name: "Splink"
genre: "other"
url: "https://github.com/moj-analytical-services/splink"
repo: "moj-analytical-services/splink"
license: "MIT"
stars: 2649
language: "Python"
created: "2019-11-22"
updated: "2026-12-24"
forks: 306
open_issues: 223
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 120431
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136615978356117956"]
fetched_at: "2026-12-26T15:18:10.086546+00:00"
---

# Splink

## 出来ること

- 一意の識別子がないデータセットのレコードを確率的に照合し、重複排除やレコード間のリンクを作成できます。ペア単位の予測をクラスタリングして推定IDを生成できます。READMEは、DuckDBを使うPython実行に加え、Sparkなどの大規模データ向けバックエンドを挙げています。

## 目的・背景

- レコードに共通の一意識別子がない場合のデータ照合・重複排除を目的とします。READMEによると、Fellegi–Sunterモデルを基礎にカスタマイズを加えたアルゴリズムです。READMEは複数の相関が強すぎない列があるデータに向くとし、単一の「bag of words」列での照合には向かないと説明しています。速度・精度に関するREADMEの記述はプロジェクト側の説明であり、ここでは独立に検証していません。

## 依存関係

- READMEには、標準のPython利用ではDuckDBバックエンド、追加バックエンドとしてSparkおよびPostgreSQLの任意インストール方法が記載されています。

## 実行条件

- README記載の対応Pythonは3.9以上です。pipまたはcondaで導入でき、Spark／PostgreSQL向けには追加の依存指定があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`pip install splink`後、`DuckDBAPI`、`Linker`、`SettingsCreator`などを読み込み、比較設定とブロッキングルールを作成します。続いて確率やパラメータを推定し、`linker.inference.predict(...)`でペア予測、`linker.clustering.cluster_pairwise_predictions_at_threshold(...)`でクラスタを生成します。コード例は公式READMEのSplink 5向け記法です。

## 変更履歴

- 2026-12-26: 初回登録
