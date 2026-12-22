---
name: "Graph of Skills (GoS)"
genre: "coding-agent"
url: "https://github.com/davidliuk/graph-of-skills"
repo: "davidliuk/graph-of-skills"
stars: 236
forks: 26
open_issues: 0
size_kb: 2110
language: "Python"
created: "2026-04-03"
updated: "2026-08-30"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/THEROARINGSIGGY/status/2122329689326776468"]
fetched_at: "2026-12-22T02:26:56.601900+00:00"
---

# Graph of Skills (GoS)

## 出来ること

- SKILL.md文書のライブラリからスキルグラフをオフラインで構築し、タスク時に関連スキルを順位付けして取得する。READMEでは、依存スキルや関連機能も含めてエージェント向けの上限付きバンドルを返すと説明している。評価表の数値はリポジトリ作者による報告。

## 目的・背景

- スキルライブラリ全体をエージェントのコンテキストへ入れる代わりに、タスクに役立つ可能性が高いスキルを選んで提示することを目的としている。READMEはSkillsBenchとALFWorldでの評価結果を掲載しているが、ここでは独立再現していない。

## 依存関係

- READMEに記載された依存関係の詳細は確認できない。

## 実行条件

- READMEのバッジにはPython 3.10–3.12と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要では、SKILL.md文書群からオフラインでグラフを構築し、タスク時に検索する手順を説明している。検索処理は、埋め込み類似度による候補と完全一致トークンによる候補を取得し、両候補群を統合、スキルグラフの構造（依存関係・共起）で再順位付けして、上限付きのスキルバンドルを返す。具体的なインストール・実行コマンドは提示されたREADME本文から確認できない。

## 変更履歴

- 2026-12-22: 初回登録
