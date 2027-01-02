---
name: "forex-postmortem"
genre: "finance-quant"
url: "https://github.com/djctwo/forex-postmortem"
repo: "djctwo/forex-postmortem"
license: "unknown"
stars: 4
language: "MQL5"
created: "2026-08-01"
updated: "2026-08-01"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 993
archived: false
flags: ["unverified"]
risk_notes: "損失額・取引成績・分析結果はREADMEに記載された作者の報告で、独立検証は未確認。READMEではデモ口座上のシステムと実口座での損失事例を区別して記載している。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/sera00111/status/2130166481644142592"]
fetched_at: "2027-01-02T08:10:30.238806+00:00"
---

# forex-postmortem

## 出来ること

- READMEによると、MetaTrader 5向けの5つのEA、取引履歴をCSVに出力する13モジュールの分析プログラム、改訂履歴と検証条件を使った更新手順をまとめている。作者は、7か月の運用で資金が5,000ドルから3,807.61ドルになり、固定出口での最終検証25ポジションは平均-23.18ドル/取引だったと報告している。これらの数値はREADME中の作者報告であり、独立測定ではない。

## 目的・背景

- 損失を出した自動売買システムの構築・計測・終了判断を、実数値とともに記録する事後検証資料。READMEは、部分決済条件が毎ティック再発火してポジションを意図より細かく分割決済した不具合と、その修正後も事前登録した成績基準を満たさなかった経緯を説明している。

## 依存関係

- READMEに記載された構成はMQL5のEAと分析プログラム、MetaTrader 5、Windows VPS上の24時間パイプライン。その他の依存関係は確認できない。

## 実行条件

- READMEはMetaTrader 5とWindows VPSでの運用を記載している。利用者向けの完全なセットアップ条件や必要バージョンは、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できる検証の流れは、取引履歴を分析プログラムでCSV化し、取引ごとの指標やEA別監査、出口条件の反実仮想分析を確認し、数値と事前に定めた基準に沿って改訂を記録・検証すること。具体的な導入・実行コマンドは確認できない。

## 変更履歴

- 2027-01-02: 初回登録
