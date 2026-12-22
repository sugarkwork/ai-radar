---
name: "FinanceDataReader"
genre: "finance-quant"
url: "https://github.com/FinanceData/FinanceDataReader"
repo: "FinanceData/FinanceDataReader"
license: "MIT"
stars: 1589
language: "Python"
created: "2018-04-19"
updated: "2026-12-10"
forks: 416
open_issues: 8
commits_30d: 69
commit_cadence: "daily"
commits_90d: 71
size_kb: 3303
archived: false
flags: ["unverified"]
risk_notes: "READMEにはデータ提供元ごとの更新頻度、遅延、正確性や継続性の保証が示されていません。取得データの実用性や再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:41:57.195426+00:00"
---

# FinanceDataReader

## 出来ること

- 公式READMEでは、株価・指数・為替・商品・経済指標などの取得、各市場の銘柄一覧、価格や一覧データのCLI出力を紹介しています。README記載の利用例には `fdr price AAPL --start 2024`、`fdr listing KRX`、Pythonでの `fdr.DataReader('KS11', '2020')` があります。これらはREADMEに記載された機能・例であり、実際のデータ取得や正確性は確認していません。

## 目的・背景

- READMEは、金融データを一行で取得するPythonライブラリと説明し、会員登録やAPIキー設定なしで利用できるとしています。これは作者による説明です。

## 依存関係

- READMEには `pip install finance-datareader` のほか、uvを使う場合の `uv add finance-datareader` と `uv tool install finance-datareader` が記載されています。個別の依存パッケージ一覧は提示されたREADME本文から確認できません。

## 実行条件

- README記載ではPythonライブラリとして利用でき、CLIは `fdr` コマンドまたはuvの `uvx --from finance-datareader fdr ...` で実行する例があります。対応OS、必要なPython版、ネットワークやデータ提供元ごとの追加条件はREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install finance-datareader` を実行し、Pythonで `import FinanceDataReader as fdr`、続けて `df = fdr.DataReader('KS11', '2020')` として指数データを取得します。実行結果は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
