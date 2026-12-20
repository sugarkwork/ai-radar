---
name: "Hermes Marketing Dashboard"
genre: "other"
url: "https://github.com/tonbistudio/hermes-marketing-dashboard"
repo: "tonbistudio/hermes-marketing-dashboard"
stars: 22
forks: 4
open_issues: 0
size_kb: 29
language: "Python"
created: "2026-10-27"
updated: "2026-10-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122177873049997543"]
fetched_at: "2026-12-20T19:15:50.558912+00:00"
---

# Hermes Marketing Dashboard

## 出来ること

- 作者のREADMEによると、マーケティングパッケージ内のファイルを読み、キャンペーン支出と上限、日別配信、配置・年齢・性別ごとの支出とクリック、承認状況、予算、実行ログを表示するHermesデスクトップアプリ用プラグインです。ページ上での再構築にも対応すると説明されています。READMEはデータを読み取って表示するものとし、広告プラットフォームやストアには接続しないとしています。機能の説明は作者によるもので、独立した動作検証はありません。

## 目的・背景

- 作者の説明では、マーケティング処理を行うジョブやスクリプトなどがスナップショットを生成し、プラグインがそれをHermesのMarketingページに表示します。指定されたパッケージ構成を使えば、Marketerエージェント以外の処理でも利用できるとしています。

## 依存関係

- README記載の必要条件はHermes 0.22.5以降です。デスクトップ画面はHermesが未コンパイルのESMとして読み込み、`@hermes/plugin-sdk`、`react`、`react/jsx-runtime`をimportできると説明されています。

## 実行条件

- READMEによると、プラグインをHermesのpluginsフォルダーに配置し、`config.yaml`で有効化してgatewayを再起動します。パッケージの場所は `$HERMES_HOME/local/marketing-dashboard.yaml` の `packages:`、`local/marketer.yaml` の `package:`、または `MARKETING_DASHBOARD_PACKAGES` 環境変数で指定できます。デスクトップアプリでCapabilities → Plugins → Marketingを有効にします。別マシン上のHermesに接続する場合は、READMEに記載されたデスクトッププラグインファイルの配置手順も必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`git clone https://github.com/tonbistudio/hermes-marketing-dashboard ~/.hermes/plugins/marketing-dashboard` で配置し、Hermesの `config.yaml` で `marketing-dashboard` を有効化して `hermes gateway restart` を実行します。次に `$HERMES_HOME/local/marketing-dashboard.yaml` に対象パッケージを `packages:` として指定し、デスクトップアプリでMarketingプラグインを有効にします。例データを試す場合は `python3 examples/make_example.py` と `python3 marketing_snapshot.py examples/northwind-candles --write` を実行する手順がREADMEにあります。例のNorthwind Candlesの数値は架空と明記されています。

## 変更履歴

- 2026-12-20: 初回登録
