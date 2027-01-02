---
name: "Polymarket Trading Bot: A 45-Day Autopsy"
genre: "finance-quant"
url: "https://github.com/clee12111/polymarket-autopsy"
repo: "clee12111/polymarket-autopsy"
license: "unknown"
stars: 4
language: "Python"
created: "2026-05-15"
updated: "2026-05-15"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2137
archived: false
flags: ["unverified"]
risk_notes: "取引結果と分析は作者のプロジェクト報告で、独立検証は確認できていない。図の再生成に必要なSQLite元データは公開リポジトリに含まれず、重大な技術レビュー向けに要請可能とREADMEに記載。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/sera00111/status/2130166481644142592"]
fetched_at: "2027-01-02T08:11:42.205715+00:00"
---

# Polymarket Trading Bot: A 45-Day Autopsy

## 出来ること

- Polymarketの暗号資産取引ボットを45日間構築・運用した過程の技術的な事後検証を読める。READMEは、紙上損益を約135倍に膨らませた3種類の測定バグ、紙上EVと実取引EVの順位相関が−0.43だったという作者の分析、方法論・インフラ判断・限界をまとめた技術資料を案内している。

## 目的・背景

- READMEによると、プロジェクトは小幅な損失で終了し、作者は方法論を主な成果としている。2ページの要約、15ページの技術的事後検証、作業時の法医学的記録が公開されている。結果や相関値は作者の報告であり、独立した検証結果としては扱わない。

## 依存関係

- READMEに記載された図の生成スクリプトはmatplotlibを使用し、SQLiteデータベースを参照する。元データのfleet.dbとlive_state.dbは公開リポジトリに含まれていない。

## 実行条件

- READMEは図の生成スクリプトと必要なSQLiteデータベースについて説明しているが、Pythonやmatplotlibのバージョン、OS、その他の実行条件は記載していない。元データは非公開の作業環境にあり、READMEでは重大な技術レビュー向けに要請可能としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- まずREADMEが案内する2ページの要約（reflective_2page.pdf）を読み、詳細が必要なら15ページの技術的事後検証（autopsy.pdf）を参照する。図生成スクリプトの再現には公開されていない元データが必要。

## 変更履歴

- 2027-01-02: 初回登録
