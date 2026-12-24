---
name: "TradingView Edge Pack"
genre: "finance-quant"
url: "https://github.com/Episode-lab/TradingView-Edge-Pack"
repo: "Episode-lab/TradingView-Edge-Pack"
flags: ["unverified"]
risk_notes: "READMEは個人利用・研究用とし、金融助言ではなく利益を保証しないと説明している。表示される統計は過去データに基づく。売買判断や将来の成果への有効性は未確認。"
stars: 2
forks: 2
open_issues: 0
size_kb: 3847
language: "unknown"
created: "2026-12-18"
updated: "2026-12-24"
archived: false
license: "MPL-2.0"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2136055004301808057"]
fetched_at: "2026-12-24T19:28:55.446253+00:00"
---

# TradingView Edge Pack

## 出来ること

- READMEによると、暗号資産チャート向けのPine Script v6インジケーター8種類を収録。反転候補、出来高・値幅、複数時間足の圧力、現物と無期限先物のフロー、清算密度、注文ブロックや需給ゾーン、マクロ指標のリスクスコア、エントリー・損切り・利確ラインとアラートを扱う。これは作者が説明する機能で、分析の正確さや取引上の有効性は独立検証されていない。

## 目的・背景

- チャート上の状況把握を補助するインジケーター集。READMEは、各スクリプトを文脈把握用のツールと位置付け、単体で完結する取引システムではないとしている。

## 依存関係

- TradingView上で利用。READMEには公開ライブラリ `liquid-trader/ErrorFunctions` と `TradingView/Color` のimportが記載されている。

## 実行条件

- README記載では、E4B・E5Lのネイティブfootprintを完全に利用する場合とE6Nの利用にはTradingView有料プランが必要。他のスクリプトは無料プランで動作するとされるが、無料プランでは1チャートに置けるインジケーター数に制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでチャートを開き、下部のPine Editorを開く。リポジトリの `scripts/` 内から使うスクリプト全文をコピーして新しいPine Editorスクリプトに貼り付け、Add to chartを選ぶ。READMEは初回テスト時にコードを編集せず、標準ローソク足チャートを使うよう案内している。

## 変更履歴

- 2026-12-24: 初回登録
