---
name: "Adapty Paywall Expert"
genre: "coding-agent"
url: "https://github.com/adaptyteam/paywall-expert"
repo: "adaptyteam/paywall-expert"
flags: ["unverified"]
risk_notes: "分析精度や推奨の実用性は独立検証されていません。READMEの例・効果説明は配布者の記述として扱い、再現性は未確認です。"
stars: 1204
forks: 72
open_issues: 1
size_kb: 35
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2136674626981761411"]
fetched_at: "2026-12-26T05:31:23.069037+00:00"
---

# Adapty Paywall Expert

## 出来ること

- READMEによると、ペイウォール画像の監査、価格・A/Bテストの評価、必要サンプル数の提示、価格比較、ファネル上の弱点の指摘、App Review上のリスク確認、新しいペイウォール案の作成、過去の判断の記録を行うスキルです。通常の文章で質問する使い方も記載されています。

## 目的・背景

- READMEは、コンバージョン率だけでなくユーザー当たり純収益を判断基準にし、小標本ではHOLDを返す設計だと説明しています。README中の数値例や判断説明は配布者の記述であり、独立した効果検証ではありません。ベンチマークはAdaptyのState of Paywalls 2026に基づくとREADMEにあります。

## 依存関係

- READMEによると、計算部分は同梱の `scripts/pw.py` によるもので、Python 3.8以上が必要で、追加パッケージは不要です。

## 実行条件

- READMEにはClaude Codeプラグインまたは通常のスキルとしての導入手順があり、Codex、Cursorなどでは `npx skills add adaptyteam/paywall-expert` を使う案内もあります。導入後に新しいセッションを開始するよう記載されています。回答は入力に使う言語で行うとREADMEは説明していますが、対応言語の一覧は示されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add adaptyteam/paywall-expert`、続けて `/plugin install paywall-expert@paywall-expert` を実行し、新しいセッションを開始します。通常のスキルとして使う場合は `git clone https://github.com/adaptyteam/paywall-expert ~/.claude/skills/paywall-expert` とREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
