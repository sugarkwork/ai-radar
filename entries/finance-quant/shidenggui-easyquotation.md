---
name: "easyquotation"
genre: "finance-quant"
url: "https://github.com/shidenggui/easyquotation"
flags: ["unverified"]
risk_notes: "外部の行情提供元に依存する。READMEの速度表記はネットワーク正常時の著者の説明であり、現在の応答速度や取得成功率は不明。集思録の一部データはCookie未設定時に制限があり、指数ETFには金ETF・貨幣ETFが含まれないと記載されている。"
repo: "shidenggui/easyquotation"
stars: 5513
forks: 1520
open_issues: 7
size_kb: 236
language: "Python"
created: "2015-12-23"
updated: "2026-02-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:10:31.889077+00:00"
---

# easyquotation

## 出来ること

- 新浪・腾讯の行情取得、全市場の株価スナップショット、銘柄を指定した単数・複数の取得に対応する手順がある。腾讯の香港株リアルタイム行情と日足、集思録の指数ETF照会の使用例も掲載されている。

## 目的・背景

- 株価などの市場データをPythonから取得し、量的分析などに利用するためのライブラリ。READMEでは新浪・腾讯の無料リアルタイム行情と集思録のデータを取得先として挙げている。取引注文機能はREADMEに記載されていない。

## 依存関係

- READMEにはeasyquotationのpipインストール手順がある。個別の依存パッケージやバージョン制約は記載されていない。集思録ではCookieを任意設定でき、未設定時は一部データに制限がある。

## 実行条件

- Pythonのインポート例とpipによる導入手順がある。行情取得には提供元へのネットワーク接続が必要となる。対応OSやPythonの対応バージョンはREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install easyquotation` で導入する。
2. Pythonで `import easyquotation` を実行する。
3. `quotation = easyquotation.use('sina')` で取得先を選ぶ。腾讯は `'tencent'` または `'qq'` を指定する。
4. `quotation.market_snapshot(prefix=True)` で全市場の行情を取得する。個別銘柄は `quotation.real(['000001', '162411'])` を使う。
5. 香港株行情は `easyquotation.use('hkquote')`、日足は `easyquotation.use('daykline')` を選択して `real` を呼び出す。

## 変更履歴

- 2026-12-25: 初回登録
