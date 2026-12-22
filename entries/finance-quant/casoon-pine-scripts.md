---
name: "Pine Scripts by WavesUnchained"
genre: "finance-quant"
url: "https://github.com/casoon/pine-scripts"
flags: ["low-quality", "unverified"]
risk_notes: "READMEは一部の旧スクリプトに誤った計算や将来情報の混入などが残る可能性を明記し、掲載戦略をすべてNot readyとしている。 投稿は戦略回測を紹介しているが、READMEでは掲載された全戦略がNot ready。収益性や汎用的なシグナル有効性は確認できない。旧版にはコンパイルが通っても誤った結果を出す例があると作者が報告。日本語対応は不明。"
repo: "casoon/pine-scripts"
stars: 33
forks: 6
open_issues: 3
size_kb: 7223
language: "BBCode"
created: "2026-02-23"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/_zheergen/status/2121926677861446034"]
fetched_at: "2026-12-21T11:00:15.477130+00:00"
---

# Pine Scripts by WavesUnchained

## 出来ること

- 市場構造・トレンド・モメンタム・複数条件のスコアリングを扱う指標を収録。独立した戦略スクリプトには方向フィルター、確定足条件、クールダウン、コストモデル、ランダムエントリー比較が含まれると作者は説明している。Claude Code用の指標レビュー、コード監査、入力データ妥当性確認のスキルも収録。

## 目的・背景

- チャート分析の概念をPine Scriptで探索し、指標の論理と銘柄ごとの入力データの妥当性を検討するための継続的なアイデア集。作者はPineだけではシグナルが偶然を上回ることを示せないと注意している。

## 依存関係

- 指標の利用にはTradingViewのPine Script Editorを使用。データソース監査にはpython3を使用する。Python監査の追加パッケージ要件はREADMEに記載なし。

## 実行条件

- Pine v6。READMEによれば確定足、上位足の未確定値、ピボットの事後確定、銘柄ごとの出来高の意味に注意が必要。戦略の評価結果と条件は各strategy_assessment.mdを参照。ライセンスはMITと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 任意の.pineファイルを開いて内容をコピー。TradingViewのPine Script Editorに貼り付け、Add to Chartを選択する。

## 変更履歴

- 2026-12-22: 初回登録
