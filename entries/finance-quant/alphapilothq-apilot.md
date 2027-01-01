---
name: "AlphaPilot (apilot)"
genre: "finance-quant"
url: "https://github.com/AlphaPilotHQ/apilot"
repo: "AlphaPilotHQ/apilot"
license: "Apache-2.0"
stars: 307
language: "Python"
created: "2026-12-16"
updated: "2027-01-01"
forks: 39
open_issues: 56
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9424
archived: false
flags: ["unverified"]
risk_notes: "README掲載の収益率、Rank IC、最大ドローダウンなどは作者側の報告で、独立検証済みの実績ではありません。バックテスト設定や期間の記載はありますが、再現性と実運用での有効性は確認していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/_zheergen/status/2138882129090232717"]
fetched_at: "2027-01-01T08:04:25.868949+00:00"
---

# AlphaPilot (apilot)

## 出来ること

- 公式READMEによると、米国株・ETF、中国A株・ETF、暗号資産の価格や関連データを取得できます。READMEは、退場済み銘柄・ETF・暗号資産先物、過去の指数構成銘柄、米国のマクロデータも掲載対象として説明しています。`load_bars` と `load_table` を使うPython例があり、Parquetファイルを apilot なしで取得する方法も案内されています。

## 目的・背景

- 金融データの取得と、因子研究、機械学習、ポートフォリオのバックテスト、実取引を扱うオープンソースの量的取引エンジンです。READMEは、現在の構成銘柄だけを使うバックテストと各時点の構成銘柄を使うバックテストを比較し、サバイバーシップ・バイアスの例として紹介しています。収益率などの数値はREADMEの作者側の報告であり、独立検証済みとは確認できません。

## 依存関係

- READMEの基本例は `pip install apilot` です。暗号資産のLightGBM例では `pip install "apilot[training]"` を案内しています。

## 実行条件

- READMEにはPython 3.12以上と記載されています。例ではPythonから `apilot` を利用し、銘柄IDや市場・テーブル名を指定してデータを読み込みます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って `pip install apilot` を実行し、Pythonで `import apilot as ap` を行います。価格データは `ap.load_bars("NVDA-USD-STOCK", "1d", start="2025-01-01").df`、財務データは `ap.load_table("us", "financials", symbols=["NVDA"], years=[2025])` の形で取得できます。LightGBMを使う暗号資産の例は、リポジトリをcloneして `pip install "apilot[training]"` の後に `python examples/crypto_ml.py` を実行する手順です。

## 変更履歴

- 2027-01-01: 初回登録
