---
name: "Standard Deviation + Vol-Scaled Reclaim Engine"
genre: "finance-quant"
url: "https://github.com/NQ-stats-MX/standard-deviation-and-vol-scaled-engine"
repo: "NQ-stats-MX/standard-deviation-and-vol-scaled-engine"
license: "unknown"
stars: 6
language: "unknown"
created: "2026-12-06"
updated: "2026-12-07"
forks: 3
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 85
archived: false
flags: ["unverified"]
risk_notes: "READMEにある市場特性や推定器の精度に関する説明は作者の記述であり、独立検証済みの結果ではない。売買成績、手数料を含むバックテスト条件、実運用での有効性は確認できていない。提示されたREADME本文が途中で終わっているため、依存関係、完全な実行条件、ライセンス条件の詳細は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132715582143472051"]
fetched_at: "2026-12-26T10:43:57.089404+00:00"
---

# Standard Deviation + Vol-Scaled Reclaim Engine

## 出来ること

- READMEでは、株価指数先物やperpetual向けのTradingView Pine Script v6統計的平均回帰オーバーレイとして説明されている。上下非対称のボラティリティ推定、黄金比を使う7段階の価格グリッド、ブレイク後に価格がレンジへ戻るのを待つ状態判定、方向効率によるフィルター、インプライド・ボラティリティのレジームフィルター、4行のHUDを備えると作者は説明している。

## 目的・背景

- 作者は、株価指数の日中変動には上下の非対称性、ボラティリティのクラスタリング、トレンドと平均回帰のレジーム変化があるとし、対称な標準偏差帯や水準への単純なタッチ判定では逆張りが不利になる場合があるとしている。これはREADMEに記された設計意図と市場に関する説明で、独立した検証結果ではない。

## 依存関係

- README冒頭でPine Script v6と記載。その他の依存関係は提示されたREADME範囲から確認できない。

## 実行条件

- READMEではTradingViewのPine Script v6用インジケーターと説明され、株価指数先物やperpetualを想定している。完全な設定・実行手順や必要なアカウント条件は提示されたREADME範囲から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME範囲には、コードの取得からTradingView上での追加までの具体的な導入手順が含まれていない。READMEのConfiguration ReferenceとOperational Workflowの項目が案内されているが、本文は途中で終わっているため内容は確認できない。

## 変更履歴

- 2026-12-26: 初回登録
