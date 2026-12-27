---
name: "anofox-decide"
genre: "eval"
url: "https://github.com/DataZooDE/anofox-decide"
repo: "DataZooDE/anofox-decide"
license: "MIT"
stars: 5
language: "C++"
created: "2026-09-29"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 100
size_kb: 3150
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124858162150809692"]
fetched_at: "2026-12-27T13:32:58.788656+00:00"
---

# anofox-decide

## 出来ること

- DuckDBのSQL関数で、文章や構造化データに対する二択の確率、指定候補からの選択、順序尺度のスコアを評価できる。READMEは複数質問の一括評価、accuracy・Brier score・ECEなどの指標、Platt scalingによる校正も記載している。モデルはホスト型API、ローカルサーバー、オフライン実行を選べると説明されている。

## 目的・背景

- 自然言語で記述した判断基準をSQLクエリ内に置き、モデルのラベルだけでなく確率を得て、利用者が閾値や評価指標を扱えるようにするプロジェクト。

## 依存関係

- READMEではDuckDB拡張として案内され、DuckDB 2.0のDECIDE SQL方言とDuckDB 1.5.6以降のSQL関数の対応が記載されている。モデルプロバイダーや実行方式によって追加条件が異なる。

## 実行条件

- 標準インストール例はDuckDBで `INSTALL anofox_decide FROM community; LOAD anofox_decide;`。README記載の対応版はDuckDB 2.0および1.5.6。リモートプロバイダーは `anofox_decide_allow_remote` の明示的な有効化が必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DuckDBで拡張をインストールして読み込み、テーブルの文章列に `decide_probability(text, '判断文')` や `decide_choice(text, '質問', ['候補1', '候補2'])` を適用する。モデル登録などの設定は選択したプロバイダーに応じて行う。

## 変更履歴

- 2026-12-27: 初回登録
