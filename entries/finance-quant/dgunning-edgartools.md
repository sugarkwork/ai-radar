---
name: "EdgarTools"
genre: "finance-quant"
url: "https://github.com/dgunning/edgartools"
repo: "dgunning/edgartools"
license: "MIT"
stars: 3090
language: "Python"
created: "2022-12-24"
updated: "2026-12-26"
forks: 590
open_issues: 43
commits_30d: 93
commit_cadence: "daily"
commits_90d: 100
size_kb: 899820
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「増資・資金調達の追跡」および2つの財報を比較してリスク警告の増加を探す機能は、確認したREADMEでは裏付けられない。APIキーは不要と記載されているが、SECへの各リクエストには連絡先メールアドレスの設定が必要。SECの公正利用上限は毎秒10リクエスト。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/oragnes/status/2136996608437027160"]
fetched_at: "2026-12-27T11:12:47.813667+00:00"
---

# EdgarTools

## 出来ること

- SEC提出書類の全文検索、財務諸表の取得、13Fの機関投資家保有情報、Form 4のインサイダー取引、N-PORTのファンド保有情報などをPythonから扱える。書類本文をMarkdownで取得でき、READMEにはMCPサーバーのセットアップ資料への案内もある。

## 目的・背景

- SEC提出書類をPythonで解析し、財務データや提出書類の内容を検索・構造化して利用するライブラリ。投稿者は持ち株や経営者の取引などの調査用途を紹介している。

## 依存関係

- READMEのQuick StartはPython 3.11以上を実行条件として示し、`uv add edgartools` または `pip install edgartools` での導入例を掲載している。

## 実行条件

- SECへのリクエストには連絡先メールアドレスの設定が必要。APIキーや登録、レート制限ティアは不要とREADMEに記載されている一方、SECの公正利用上限は毎秒10リクエスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv add edgartools` または `pip install edgartools` で導入する。2. `from edgar import Company, set_identity` を読み込み、`set_identity("your.name@example.com")` で連絡先を設定する。3. `Company("NVDA").income_statement(periods=5)` のように提出書類由来のデータを取得する。

## 変更履歴

- 2026-12-27: 初回登録
