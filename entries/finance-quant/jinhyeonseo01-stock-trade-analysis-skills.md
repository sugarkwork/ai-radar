---
name: "Stock Trade Analysis Skills"
genre: "finance-quant"
url: "https://github.com/jinhyeonseo01/stock-trade-analysis-skills"
repo: "jinhyeonseo01/stock-trade-analysis-skills"
license: "MIT"
stars: 2
language: "Python"
created: "2026-08-10"
updated: "2026-08-12"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5521
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された分析機能や出力の有効性、バックテストの条件・実績、実運用での再現性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:36:25.269354+00:00"
---

# Stock Trade Analysis Skills

## 出来ること

- READMEによると、Codex Skillが市場・企業情報の収集と出典付き入力の整理を担い、Pythonの決定論的エンジンが計算を行います。対象として株式、ETF、暗号資産が挙げられ、分析結果の検証、条件付きの判断計画、INSIGHTS.jsonとHTMLレポートの作成手順が説明されています。README記載の機能や効果は独立実測していません。

## 目的・背景

- AIによる情報収集・構造化と計算処理を分け、根拠のないスコアや確率を避けながら、根拠・矛盾・不明点を含む条件付き調査結果をまとめる設計です。

## 依存関係

- READMEはPythonエンジンの実行手順を示しています。必要なPythonバージョン、追加パッケージ、外部サービス/APIの必須条件は、確認したREADMEの記載からは特定できません。

## 実行条件

- READMEはCodex Skillとしてのインストールと、入力JSONを用いたPythonエンジンの実行を案内しています。分析時に最新情報を調べる手順も記載されています。OS、Pythonの対応バージョン、APIキーや料金の必須条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、`skills/analyze-stock-decision`をCodexのユーザーSkillsディレクトリへ導入し、新しいメッセージから`$analyze-stock-decision`を使います。分析対象、基準日、期間などを指定し、Skillの指示に従って情報収集・入力JSON作成・エンジン実行・結果検証を行います。READMEにはエンジンのコマンド例もあります。

## 変更履歴

- 2026-12-27: 初回登録
