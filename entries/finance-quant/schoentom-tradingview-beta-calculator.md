---
name: "Risk Intelligence Dashboard"
genre: "finance-quant"
url: "https://github.com/SchoenTom/tradingview-beta-calculator"
repo: "SchoenTom/tradingview-beta-calculator"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はStock SDKをJavaScript/TypeScript製と説明しているが、対象READMEはRisk Intelligence DashboardをPine Script v6として示している。 投稿のJavaScript/TypeScript製Stock SDKという説明と、READMEのPine Script v6という記載が一致しない。113個のMCPツール、ブラウザー用SDK、Claude/Codex連携はREADMEでは確認できない。金融指標の実用性・再現性は未確認。"
stars: 3
forks: 2
open_issues: 0
size_kb: 63
language: "unknown"
created: "2026-01-23"
updated: "2026-02-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135177959279587404"]
fetched_at: "2026-12-23T22:34:07.523366+00:00"
---

# Risk Intelligence Dashboard

## 出来ること

- READMEによると、TradingView上でベータ、相関、Sharpe、Sortino、最大ドローダウンなどを表示する。5指標を重み付けして1〜10のリスクスコアを算出し、市場に応じたベンチマークを自動選択する設計。将来の損益やリスクを保証するものではない。

## 目的・背景

- 資産の市場感応度と価格変動、下落幅、リスク調整後リターンを一覧で比較するための指標。ベータには長期相関と短期ボラティリティを組み合わせる方式と標準CAPM方式が記載されている。

## 依存関係

- TradingViewのPine Script v6を使用する。READMEにはUSDの無リスク金利の取得先としてUS03MYが記載されている。その他の依存関係は添付READMEから確認できない。

## 実行条件

- READMEの既定値は参照期間252日、ベンチマーク自動選択、無リスク金利自動設定、F&Pベータ方式、短期窓63日。短期窓は20〜126日。料金や必要なTradingViewプランは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのConfigurationに従い、参照期間とベンチマークを選択する。Beta MethodでF&PまたはStandard CAPMを指定し、必要ならShort Windowと無リスク金利を調整する。README抜粋にはTradingViewへのスクリプト導入手順は記載されていない。

## 変更履歴

- 2026-12-23: 初回登録
