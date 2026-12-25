---
name: "Index Breadth"
genre: "finance-quant"
url: "https://github.com/davidmartinblog/index-breadth-indicator"
flags: ["unverified"]
risk_notes: "ウェイトは2026-08-18時点のスナップショット。対象30銘柄はQQQの約75%、SPYの約54%をカバーする。バックテストと両環境の一致結果は作者の報告で、テストハーネスは同梱されていない。thinkorswim版はライブチャートでの使用実績がTradingView版より少ない。"
repo: "davidmartinblog/index-breadth-indicator"
stars: 4
forks: 0
open_issues: 0
size_kb: 19
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2133574755127378203"]
fetched_at: "2026-12-25T02:47:26.019756+00:00"
---

# Index Breadth

## 出来ること

- QQQ・SPYの主要30銘柄について、上昇・下落に属するウェイト、チャート方向との一致、加重した値動き、寄与上位5銘柄の値動きに占める割合を表示する。TradingView版では売買代金、通常時との出来高比較、VIXも表示する。

## 目的・背景

- 指数の動きが広範な銘柄によるものか、一部の大型株によるものかを把握する教育用の指標。作者は52銘柄、45,907件のブレイクアウトを調べ、幅の指標ではその後の成否を区別できなかったと報告している。売買判断や価格予測を目的としない。

## 依存関係

- TradingView版はPine Script v6、thinkorswim版はthinkScriptを使用する。thinkScriptファイルの再生成にはPythonで tools/build_breadth.py を実行する。外部Pythonパッケージの要否はREADMEに記載がない。

## 実行条件

- 1分足を推奨する。初期設定は直近5本、対象30銘柄。09:30の寄り付きからの測定も選択できる。thinkorswimではQQQとSPYに別々のスクリプトを使う。データのない銘柄は計算から除外される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewではPine Editorに tradingview/index_breadth.pine の全内容を貼り付け、保存してAdd to chartを選ぶ。1分足でQQQまたはSPYを設定する。thinkorswimではCharts > Studies > Edit Studies > Createから対象のthinkScriptを貼り付け、保存して1分足に追加する。最初のラベルで取得銘柄数を確認する。

## 変更履歴

- 2026-12-25: 初回登録
