---
name: "Trade Plan Ladder"
genre: "finance-quant"
url: "https://github.com/imsoso/trade-plan-ladder"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はIndex Breadthの市場幅分析指標と説明するが、対象READMEはTrade Plan Ladderを利用者自身の取引計画を描画する指標として明示している。 元投稿のQQQ/SPY構成銘柄分析、VIX、thinkorswim対応、52銘柄・45,907回のバックテストは添付READMEで確認できない。対象リポジトリの機能として掲載しない。数量は満額計算で、口座条件との照合が必要。"
repo: "imsoso/trade-plan-ladder"
stars: 8
forks: 4
open_issues: 0
size_kb: 11
language: "unknown"
created: "2026-11-20"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2133574755127378203"]
fetched_at: "2026-12-25T02:47:31.503143+00:00"
---

# Trade Plan Ladder

## 出来ること

- 自分で設定したA1/A2の指値ゾーン、Bの連続足終値による確認、Cの押し目、無効化ライン、硬いストップ、目標をチャートに表示する。各分割の数量とリスクリワードを計算し、数量付きアラートを出せると作者は説明している。外側・内側の自動トレンド線と遠方の水準を隠す表示も備える。注文は実行しない。

## 目的・背景

- 既に作成した取引計画を可視化し、日足終値での無効化と足内のハードストップを区別するための教育用指標。Relative %は前日終値を基準に毎日更新し、Absoluteは固定価格を使用する。

## 依存関係

- TradingViewのPine Script v6環境。追加の外部依存関係はREADMEに記載されていない。

## 実行条件

- 作者は暗号資産現物、株式、ETF、外国為替など線形価格市場を対象とし、1時間足以上を推奨している。Bの確認はチャートの時間足の終値を数える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewの公開スクリプトをチャートに追加するか、Pine EditorにTrade-Plan-Ladder-v0.2.1-public.pineを貼り付け、保存してチャートに追加する。Modeと価格水準、資金、最大リスク率を設定し、必要に応じて「Any alert() function call」のアラートを作成する。注文は利用先で別途行う。

## 変更履歴

- 2026-12-25: 初回登録
