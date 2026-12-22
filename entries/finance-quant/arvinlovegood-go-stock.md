---
name: "go-stock"
genre: "finance-quant"
url: "https://github.com/ArvinLovegood/go-stock"
repo: "ArvinLovegood/go-stock"
license: "GPL-3.0"
stars: 8463
language: "Go"
created: "2024-12-17"
updated: "2026-12-20"
forks: 1477
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 98001
archived: false
flags: ["unverified"]
risk_notes: "READMEは提示分析・バックテスト等の機能を記載していますが、バックテストの期間・手数料・検証条件や分析の実績は、この資料から確認できません。READMEも投資助言ではないと明記しています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/BTCqzy1/status/2122271595997827473"]
fetched_at: "2026-12-21T20:38:26.093642+00:00"
---

# go-stock

## 出来ること

- 公式READMEは、A株・香港株・米国株・ETF・ファンド等の市場データ表示、K線や技術分析、AIエージェントによるデータツール利用、知識ベース、ニュース・財務情報、日次振り返りや事前計画などを機能として列挙しています。視覚理解や150以上のデータツールにも言及しています。これらはREADMEに記載された機能であり、分析の正確性や投資成果を独立に確認したものではありません。

## 目的・背景

- READMEでは、個人の投資研究とワークフロー補助を目的とするデスクトップ分析ツールと説明しています。投資助言を構成せず、市場には不確実性があるため独立した判断を促す旨も記載されています。

## 依存関係

- README記載の構成は Wails、Vue 3、Vite、Go、SQLite用の純Goドライバー、Eino Agentフレームワークです。開発・ビルドの基準として Go 1.27、Node.js 20.19以降、npm、Wails CLIを挙げています。Linuxデスクトップ実行にはGTKとWebKitのランタイムが必要と記載されています。

## 実行条件

- READMEによると、Windows 10以降を主要な開発・検証環境とし、Windows、Linux、macOS向けの配布物を案内しています。Linuxでは実行権限の付与とGTK/WebKitランタイムの導入が必要な場合があります。macOSの配布物は未公証で、初回起動時にOSの警告が出る場合の対処手順がREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発手順は、`cd frontend`、`npm install`、`cd ..`、`wails dev` の順に実行してデスクトップ開発モードを起動します。配布版を利用する場合はREADMEが案内するGitHub Releasesから対象OS・CPU向けの配布物を選びます。Linuxでは解凍後に実行権限を付与し、必要なGTK/WebKitランタイムを用意するよう記載されています。

## 変更履歴

- 2026-12-22: 初回登録
