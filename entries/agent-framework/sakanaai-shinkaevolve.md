---
name: "ShinkaEvolve"
genre: "agent-framework"
url: "https://github.com/SakanaAI/ShinkaEvolve"
repo: "SakanaAI/ShinkaEvolve"
license: "Apache-2.0"
stars: 1636
language: "Python"
created: "2025-09-17"
updated: "2026-12-24"
forks: 315
open_issues: 5
commits_30d: 34
commit_cadence: "daily"
commits_90d: 100
size_kb: 12969
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:17:25.100467+00:00"
---

# ShinkaEvolve

## 出来ること

- LLMをコード変更の提案役として進化的探索に組み込み、プログラムの候補を世代ごとに探索・改善するフレームワーク。候補の並列評価に対応し、ローカルまたはSlurmクラスタで実行できるとREADMEに記載されている。

## 目的・背景

- 科学的なコードの自動探索と改善を目的とし、検証器があり、正しさや可読性を保ちながら性能指標を最適化するタスクに適するとREADMEは説明している。

## 依存関係

- READMEの導入例ではPython 3.10以上を指定。PyPI配布名はshinka-evolveで、Pythonからはimport shinkaを使う。

## 実行条件

- README掲載の最短例は `pip install shinka-evolve` の後に `shinka_launch variant=circle_packing_example` を実行する。READMEにはローカルまたはSlurmクラスタで候補を並列評価できるとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install shinka-evolve` を実行する。
2. `shinka_launch variant=circle_packing_example` でサンプルの進化実験を開始する。

これはREADME記載の手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-27: 初回登録
