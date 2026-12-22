---
name: "AlgoMaschine Kit"
genre: "finance-quant"
url: "https://github.com/algomaschine/algomaschine-kit"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は対象を stock-picker と呼ぶが、添付READMEは AlgoMaschine Kit と明記している。 投稿は stock-picker と A株5200銘柄超の選別を紹介しているが、対象READMEは AlgoMaschine Kit の汎用バックテスト基盤を説明している。A株の網羅数、8データ源、翌日自動検証、専門家による再採点は確認できない。実用性・再現性は未確認。"
repo: "algomaschine/algomaschine-kit"
stars: 9
forks: 1
open_issues: 0
size_kb: 505
language: "Python"
created: "2026-10-23"
updated: "2026-10-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/_zheergen/status/2122131379026903303"]
fetched_at: "2026-12-21T12:55:05.045175+00:00"
---

# AlgoMaschine Kit

## 出来ること

- 作者の説明では、ウォークフォワード検証、purged k-fold、CPCV、DSR、PBO、バックテスト監査を提供する。株式、FX、ETF、商品、暗号資産の戦略研究を想定している。実取引や利益を保証するものではない。

## 目的・背景

- 戦略の事前登録、将来情報の混入防止、試行回数を考慮した評価を通じて、バックテストの過剰適合を調べる研究用ソフトウェア。

## 依存関係

- Python 3.11、make、データ取得用の EODHD API トークンが必要。任意の Rust 高速化には Rust toolchain と maturin が必要。Claude Code 用スキルを同梱する。

## 実行条件

- README は systemd ジョブを使う実行例を示す。EODHD トークンは .env に保存し chmod 600 を指定する。Windows ネイティブ対応はREADMEでは不明。料金条件も不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README の手順に従い、make -C ~/algomaschine-kit install-skills でスキルを導入し、make -C ~/algomaschine-kit new NAME=my_idea でプロジェクトを作成する。~/projects/my_idea/IDEA.md を編集後、make data qa、make spec-lock、make review、make walkforward、make report serve、make audit の順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
