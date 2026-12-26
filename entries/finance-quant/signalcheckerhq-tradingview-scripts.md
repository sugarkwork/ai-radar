---
name: "SignalCheckerHQ TradingView scripts"
genre: "finance-quant"
url: "https://github.com/signalcheckerhq/tradingview-scripts"
repo: "signalcheckerhq/tradingview-scripts"
license: "MPL-2.0"
stars: 2
language: "unknown"
created: "2026-11-08"
updated: "2026-12-08"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "過去価格を用いる分析ツールであり、結果はチャートのデータと時間足に依存するとREADMEに記載。利益や戦略の優位性は独立検証されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136413373332119781"]
fetched_at: "2026-12-26T02:34:01.435057+00:00"
---

# SignalCheckerHQ TradingView scripts

## 出来ること

- READMEでは、Pine Script v6のTradingView用インジケーターとストラテジーテンプレート計10種を案内。コールのエントリー・損切り・利確判定、清算価格と損切りの比較、グリッド／DCAボットの損益表示、手数料込みバックテスト、TP/SL分析、EMA設定のサンプル外テスト、ストップ幅の分析、レバレッジ生存分析、ランダムエントリーとの比較を扱うと作者が説明している。全ツールは過去価格の分析用で、取引執行や取引所接続は行わない。

## 目的・背景

- READMEによると、表示上の利益と手数料や未決済ポジションを含めた損益を比較し、過去データ上で取引コールや戦略を検討するためのツール群。結果はチャートのデータと時間足に依存し、低い時間足ほど再現が細かくなると作者は説明している。

## 依存関係

- READMEに外部依存関係の記載はない。TradingView上で使う場合はPine Editorへコードを貼り付けてチャートに追加する手順が記載されている。

## 実行条件

- README記載のスクリプトはPine Script v6。TradingViewで公開版を追加するか、コードをPine Editorに貼り付けて「Add to chart」を選ぶ。入力値は設定可能で、入力項目にはツールチップがあるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewを開き、Pine Editorに対象スクリプトのコードを貼り付けて「Add to chart」を選択するか、README掲載の公開版を追加する。エントリー、損切り、利確目標、ボット範囲、手数料などの入力を設定する。

## 変更履歴

- 2026-12-26: 初回登録
