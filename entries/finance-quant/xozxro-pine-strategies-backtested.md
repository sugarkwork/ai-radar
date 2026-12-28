---
name: "pine-strategies-backtested"
genre: "finance-quant"
url: "https://github.com/xozxro/pine-strategies-backtested"
repo: "xozxro/pine-strategies-backtested"
license: "MIT"
stars: 2
language: "unknown"
created: "2026-12-22"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 5228
archived: false
flags: ["unverified"]
risk_notes: "README記載の数値は過去データを使った仮想バックテスト結果。対象期間や条件は表ごとに異なり、TradingViewとは結果が異なる場合がある。将来の成績を示すものではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/_zheergen/status/2137352043333648600"]
fetched_at: "2026-12-28T04:23:06.352636+00:00"
---

# pine-strategies-backtested

## 出来ること

- Pine Script v6のストラテジーとインジケーターを提供。READMEにはトレンド追随、平均回帰、ブレイクアウト、カレンダー、出来高・VWAP、モメンタムなどのルール例と、株式・ETF・先物・FX・暗号資産を含むバックテスト研究が記載されている。

## 目的・背景

- 日足などの過去データでルールを検証し、損益、取引数、最大ドローダウン、プロフィットファクターを確認するためのPine Script例をまとめている。READMEは、過去の結果は将来を予測せず、投資助言ではないと明記している。

## 依存関係

- READMEにはTradingViewの有料プランなしでブラウザー上のSidechair Pine editorを使えるとの記載がある。その他の依存関係はREADMEで確認できない。

## 実行条件

- READMEの手順では、ストラテジーを日足チャートに適用し、手数料とスリッページを設定してからStrategy Testerで確認する。記載例はSPYの日足で、2016-12-20から2026-12-16までの2,511本。Sidechair独自エンジンの結果はTradingViewと異なる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの各表にある「Run it」からSidechair Pine editorを開き、チャートとストラテジーを読み込む。手数料・スリッページを設定し、Strategy Testerでnet profit、trades、max drawdown、profit factorを確認する。

## 変更履歴

- 2026-12-28: 初回登録
