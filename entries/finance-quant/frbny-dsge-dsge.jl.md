---
name: "DSGE.jl — New York Fed DSGE Model"
genre: "finance-quant"
url: "https://github.com/FRBNY-DSGE/DSGE.jl"
repo: "FRBNY-DSGE/DSGE.jl"
license: "BSD-3-Clause"
stars: 974
language: "Julia"
created: "2015-11-25"
updated: "2026-10-30"
forks: 243
open_issues: 130
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2817000
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindowsではコードをテストしておらず、正常動作を保証していません。データを読み込むコードを使う場合はFRED APIキーが必要です。実行・再現性は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:49:54.516484+00:00"
---

# DSGE.jl — New York Fed DSGE Model

## 出来ること

- READMEによると、このJuliaパッケージはNew York Fedの動学的確率的一般均衡（DSGE）モデルを実装し、利用者が指定する複数のDSGEモデルの推定に使える汎用コードも提供します。READMEは、モデルの最新バージョンの資料とコードのドキュメントを案内しています。

## 目的・背景

- READMEでは、この実装はLiberty Street Economicsの記事で公開されたMATLABコードに対応するJulia実装と説明されています。モデルコードの拡張はNew York Fedの裁量で公開されると記載されています。

## 依存関係

- Juliaの登録パッケージです。データを読み込むコード（例としてREADMEに挙げられたrun_default.jl、make_packet.jl）を使う場合は、FredData.jlの案内に従ってFRED APIキーを用意する必要があります。

## 実行条件

- READMEはmainブランチがJulia v1.12へ移行したと記載し、パッケージはJulia v1.xと互換（v1.1.6時点）としています。READMEによるとWindowsではテストされておらず、動作は保証されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Julia REPLで`]`を入力してパッケージマネージャーに入り、`pkg> add DSGE`を実行します。データを読み込むコードを使う場合はFRED APIキーも設定してください。

## 変更履歴

- 2026-12-22: 初回登録
