---
name: "TickView"
genre: "finance-quant"
url: "https://github.com/svopex/TickView"
repo: "svopex/TickView"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-11-15"
updated: "2026-12-23"
forks: 3
open_issues: 1
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 3352
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2135976732096335948"]
fetched_at: "2026-12-24T09:42:04.268703+00:00"
---

# TickView

## 出来ること

- 公式READMEによると、株式、ETF、為替、先物、暗号資産などのチャートを表示でき、1〜16枚のチャート配置、29種の組み込み指標、COTレポート、Pythonによる独自指標、描画ツール、最大40銘柄のスキャナー、価格・描画線・指標シグナルのアラートを備えます。履歴リプレイでは手動取引のバックテスト、損切り・利確、スプレッド、スリッページ、手数料、統計、CSV出力を扱うと説明されています。READMEは、アプリがデータを表示するだけでブローカーへ注文を送信しないとも記載しています。これらはプロジェクトのREADMEにある機能説明で、独立した実機評価ではありません。

## 目的・背景

- READMEはTickViewをTradingViewの無料・オープンソース代替として紹介し、Python製のデスクトップ・ウェブアプリで、ローカル実行、登録不要、広告なしと説明しています。TradingView社とは無関係で、チャート描画にはTradingViewのオープンソースLightweight Chartsを利用すると記載されています。

## 依存関係

- README記載の必須実行環境はPython 3.12または3.13です。3.14はpandas-taのnumbaが未対応とされています。手動セットアップでは仮想環境を作成し、requirements.txtから依存関係をインストールします。独自指標はREADMEの説明上、tickview.indicators.api、pandas、numpyを利用します。

## 実行条件

- READMEによるとWindows、macOS、Linuxに対応します。macOS/Linuxはrun.sh、Windows 10/11はrun-windows.batで起動でき、手動起動は依存関係のインストール後にpython main.pyを実行します。データソースにより認証条件が異なり、BinanceとYahoo Financeはキー不要、AlpacaはAPIキー、Interactive Brokersは起動中のTWSまたはIB Gateway、cTraderはOpen API登録が必要とされています。

対応言語: アプリのUIはチェコ語と英語。（出典: https://github.com/svopex/TickView）
日本語対応: READMEが明記するUI言語はチェコ語と英語。日本語UI対応の記載は確認できず、日本語対応の有無は不明。（出典: https://github.com/svopex/TickView）

## 最短手順

- 公式READMEの手動手順: リポジトリを取得し、Python 3.12または3.13で仮想環境を作成・有効化してから `pip install -r requirements.txt` を実行し、`python main.py` で起動します。macOS/Linuxは `./run.sh`、Windows 10/11は `run-windows.bat` でも起動できます。独自指標は `tickview/indicators/custom/<名前>/` に配置し、README記載のIndicator派生クラス、INDICATOR変数などの構成に従います。

## 変更履歴

- 2026-12-24: 初回登録
