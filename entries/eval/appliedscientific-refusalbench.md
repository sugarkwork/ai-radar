---
name: "RefusalBench"
genre: "eval"
url: "https://github.com/AppliedScientific/refusalbench"
repo: "AppliedScientific/refusalbench"
license: "MIT"
stars: 8
language: "Python"
created: "2026-05-12"
updated: "2026-06-06"
forks: 3
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24089
archived: false
flags: ["unverified"]
risk_notes: "評価結果や再現性はREADMEの記述に基づく。独立した実行・検証はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136679150702174442"]
fetched_at: "2026-12-26T09:50:16.224164+00:00"
---

# RefusalBench

## 出来ること

- 生物学研究プロンプトに対するLLMの応答を評価し、モデル世代をまたいだ拒否傾向を比較するベンチマーク。READMEによると、141件の対応付けられたプロンプトを8つのタンパク質設計サブドメインと3段階の生物学的リスクに分け、3人のAI判定者が5段階の基準で分類する。

## 目的・背景

- 生物学研究に関するプロンプトへの拒否を、継続的に追跡・比較することを目的とする。READMEには、初回スナップショットの判定済みデータがリポジトリに含まれ、APIキーなしで統計分析を再実行できると記載されている。

## 依存関係

- READMEのQuickstartではPython 3.11以上を要求し、`make install`で`.[dev,stats]`をインストールする手順を示している。依存パッケージの詳細は、今回確認できたREADME本文の範囲では不明。

## 実行条件

- README記載の手順は、リポジトリをcloneし、仮想環境を作成・有効化してから`make install`を実行するもの。APIキー不要のモックを使う5分程度のデモとして、`python3 scripts/run_pilot_categorization.py --demo`が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`git clone https://github.com/AppliedScientific/refusalbench`、`cd refusalbench`、`python3 -m venv .venv`、仮想環境の有効化、`make install`を実行する。モックを使ったデモは`python3 scripts/run_pilot_categorization.py --demo`で起動する。

## 変更履歴

- 2026-12-26: 初回登録
