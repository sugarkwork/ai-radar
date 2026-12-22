---
name: "Stock-Picker"
genre: "finance-quant"
url: "https://github.com/cbzhang86/stock-picker"
flags: ["unverified"]
risk_notes: "性能と収益は作者の報告。旧設定の高収益は現行設定で再現できないとREADMEが明記している。資金流・題材・ランキング等の履歴データには制限がある。ライセンスはREADMEのMIT表示のみ確認でき、LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "cbzhang86/stock-picker"
stars: 84
forks: 25
open_issues: 1
size_kb: 9920
language: "Python"
created: "2026-06-12"
updated: "2026-12-09"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/_zheergen/status/2122131379026903303"]
fetched_at: "2026-12-21T12:54:38.182205+00:00"
---

# Stock-Picker

## 出来ること

- READMEによると、A株の行情取得、短線・長線の多因子採点、専門家モデルによる再評価、K線を使ったバックテスト、T+1/T+5/T+20の結果照合を扱う。バックテストでは翌営業日始値での購入、手数料、滑り、売却税などをモデル化する。実取引の注文機能は確認できない。

## 目的・背景

- 分散した市場データの取得から因子評価、選別、検証までをまとめる。作者は旧設定のバックテストと現行設定の結果は直接比較できず、過去の高収益は再現できないと説明している。

## 依存関係

- READMEはrequirements.txtによる依存関係の導入を指定。mootdx、腾讯、同花顺、东方财富、akshare等のデータ接続を説明している。ASHareHub APIキーは任意の設定として記載。個別パッケージの固定バージョンは未確認。

## 実行条件

- README記載の環境はPython 3.10以上、Windows/Linux/macOS、ネットワーク接続。mootdxの履歴は約600営業日。バックテストでは資金流・題材・龙虎榜・北向データが利用できず、実運用時の採点と条件が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/cbzhang86/stock-picker.git、cd stock-picker、pip install -r requirements.txt を実行する。選別は python scripts/eod_stock_picker.py --mode short、バックテストは python scripts/run_backtest.py --mode short。結果照合には python scripts/pick.py backfill を使用する。

## 変更履歴

- 2026-12-22: 初回登録
