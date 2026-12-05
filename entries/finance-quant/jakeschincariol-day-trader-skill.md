---
name: "The Day Trader skill"
genre: "finance-quant"
url: "https://github.com/Jakeschincariol/day-trader-skill"
repo: "Jakeschincariol/day-trader-skill"
license: "MIT"
stars: 9255
language: "Python"
created: "2026-10-20"
updated: "2026-10-20"
forks: 2205
open_issues: 65
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 414
archived: false
flags: ["unverified"]
risk_notes: "READMEの取引例やシミュレーション結果は独立検証していません。過去データを使った結果は将来の成果を保証しません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Cora64189920179/status/2124561726318469491"]
fetched_at: "2026-11-23T12:30:45.044173+00:00"
---

# The Day Trader skill

> 出典の確認日時: 2026-11-23 12:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、11個のClaudeスキルで株価チャートのスキャン、ニュース監視、エントリーと決済の計画、過去データを使った取引シミュレーション、予算・リスク確認、承認後の注文処理、価格アラート、決算情報や議員の株取引開示の確認を行います。注文処理は利用者の承認を前提とし、ペーパートレードが初期設定です。

## 目的・背景

- READMEは、取引前にセットアップやリスクを確認し、過去データで結果を調べるためのデイトレード用スキル集として説明しています。README中の取引例や結果は作者が示した例であり、独立した実績確認ではありません。

## 依存関係

- READMEによると、ツールはPython標準ライブラリで動作し、pipでの追加インストールは不要です。公開データとしてYahoo Financeのチャート、Nasdaq Traderの銘柄リスト、SEC EDGAR、House Clerkを読み取ります。注文連携にはClaudeの証券会社コネクターが必要とされています。

## 実行条件

- README記載の要件はPython 3.8以降です。SECのニュース・提出書類ツールとアナリスト機能では、設定ファイルまたはSEC_USER_AGENT環境変数に氏名とメールアドレスを設定します。利用にはClaudeまたはClaude Codeへのスキル導入が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ClaudeのチャットにリポジトリURLを貼り、「install skill」と入力します。Claude CodeではREADME記載の/plugin marketplace addおよび/plugin installコマンドで導入できます。Pythonツールを使う場合は、スキルを導入した後にREADMEの例に沿って各コマンドを実行します。

## 変更履歴

- 2026-12-05: 初回登録
