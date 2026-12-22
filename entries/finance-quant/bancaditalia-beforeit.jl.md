---
name: "BeforeIT.jl"
genre: "finance-quant"
url: "https://github.com/bancaditalia/BeforeIT.jl"
repo: "bancaditalia/BeforeIT.jl"
license: "Apache-2.0"
stars: 131
language: "Julia"
created: "2024-04-18"
updated: "2026-11-11"
forks: 24
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 16675
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:50:48.826824+00:00"
---

# BeforeIT.jl

## 出来ること

- 行動ベースのエージェントモデルで経済予測を行い、反実仮想シナリオを検討できます。READMEによると、現在はオーストリアの元のパラメータ設定とイタリア向け設定が含まれ、他国への再調整も可能です。27のEU加盟国向け初期化にはCalibrateBeforeIT.jlを利用できると説明されていますが、その作業は進行中とされています。

## 目的・背景

- BeforeIT.jlは、イタリア銀行の研究部門による行動ベース経済予測パッケージです。READMEは、参照するエージェントベースモデルが従来の経済ツールと同等の予測性能に達した最初のABMだと説明しています。これはREADME上の説明であり、この登録で独立に性能を検証したものではありません。

## 依存関係

- Julia環境が必要です。READMEは、実行前にJulia環境内でPkg.instantiate()を実行して依存関係を導入する手順を示しています。時系列の描画には、同じ環境へのPlots.jl追加が必要です。

## 実行条件

- READMEに記載された手順は、動作するJuliaのインストールを前提とします。具体的なJuliaの最低バージョンや対応OSはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 任意の作業フォルダで `julia --project=.` を実行して環境を有効化し、Julia内で `using Pkg; Pkg.add("BeforeIT"); Pkg.instantiate()` を実行します。次に `import BeforeIT as Bit`、`parameters = Bit.AUSTRIA2010Q1.parameters`、`initial_conditions = Bit.AUSTRIA2010Q1.initial_conditions`、`model = Bit.Model(parameters, initial_conditions)` を用意し、`Bit.run!(model, 20)` で20四半期のシミュレーションを実行する例が掲載されています。結果は `model.data` に保存されるとREADMEは説明しています。

## 変更履歴

- 2026-12-22: 初回登録
