---
name: "Policy Rules Database (PRD)"
genre: "finance-quant"
url: "https://github.com/Research-Division/policy-rules-database"
repo: "Research-Division/policy-rules-database"
license: "GPL-3.0"
stars: 13
language: "R"
created: "2024-03-12"
updated: "2026-12-14"
forks: 8
open_issues: 22
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 20
size_kb: 447876
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:50:43.332092+00:00"
---

# Policy Rules Database (PRD)

## 出来ること

- 連邦・州の公的扶助プログラム、税、税額控除の規則・パラメータをデータベースとして提供し、設定した世帯条件に基づく給付計算を実行する。READMEは、外部データセットを使ったマイクロシミュレーションや政策シミュレーションへの応用も可能としている。

## 目的・背景

- 米国の社会的セーフティネットの構造を分析するための、主要な公的扶助プログラムと税・税額控除をまとめたデータベース。READMEによると、Federal Reserve Bank of AtlantaのElias Ilin氏とEllyn Terry氏が当初開発した。

## 依存関係

- READMEはRおよびRStudioのインストールを案内し、必要なパッケージとライブラリはlibraries.Rに記載するとしている。個別パッケージの一覧は添付READMEでは確認できない。

## 実行条件

- ローカルにリポジトリをダウンロード・展開し、RとRStudioを用意する。projects/TEST.ymlで家族属性や給付条件を設定し、applyBenefitsCalculator.Rを実行する。結果はoutputフォルダにCSVとして保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをダウンロードして展開する。RとRStudioを用意する。
2. projects/TEST.ymlを編集して家族属性と給付条件を指定する。
3. applyBenefitsCalculator.Rを開いて実行する。
4. outputフォルダに保存されたCSV結果を確認する。
別の設定を使う場合はTEST.ymlを任意の名前に複製し、設定ファイル名に合わせてapplyBenefitsCalculator.RのPROJECTを変更する。

## 変更履歴

- 2026-12-22: 初回登録
