---
name: "吸星大法 · Skill Siphon"
genre: "coding-agent"
url: "https://github.com/JL-GUO/skill-siphon"
repo: "JL-GUO/skill-siphon"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEが説明する機能・手順の記録であり、生成物の実用性や学習効果は独立に確認していない。"
stars: 34
forks: 2
open_issues: 0
size_kb: 1129
language: "unknown"
created: "2026-11-18"
updated: "2026-12-08"
archived: false
commits_30d: 14
commits_90d: 26
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123740803851780413"]
fetched_at: "2026-12-25T21:42:31.040829+00:00"
---

# 吸星大法 · Skill Siphon

## 出来ること

- READMEによると、学習目標を渡すと関連するskillの候補を3〜5件提示し、選ばれたskillを深く読み、作業経験を学習資料にまとめる。特定のskillを名前・パス・リンクで指定して直接分析する使い方も説明されている。既定の成果物は、学習ガイド、上手になるための実践資料、出典と境界を記録する資料のMarkdown 3点。

## 目的・背景

- 高評価のskillなどに含まれる作業手順について、何をするかだけでなく理由、判断、例外も学べる資料に整理することを目的としている。READMEは、能力の習得を保証せず、実践とフィードバックが必要としている。

## 依存関係

- READMEはAgent Skillsプロトコル（SKILL.mdとreferences/）に基づき、複数の対応runtimeで利用できると説明している。具体的なruntime名や、アプリごとの導入・有効化方法は各アプリの読み込み機構に従う。

## 実行条件

- READMEの手動導入手順では、リポジトリ全体を利用アプリのskillsディレクトリに置き、アプリの読み込み機構に従って有効化する。学習対象を指定するか、領域を指定して候補提示後に選ぶ。ネット接続が使えない場合は、リアルタイムの人気情報を取得したように装わず、制約を説明する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、(1) 対応アプリのskillsディレクトリへリポジトリ全体を配置する、(2) 学びたい領域または特定のskillを指定する、(3) 領域指定なら提示された候補から選ぶ、(4) 必要に応じて重点や説明レベルを伝える、(5) 出力された学習ガイド・実践資料・出典と境界の資料を確認する、という流れ。READMEには`npx skills add https://github.com/jl-guo/skill-siphon --skill skill-siphon`による導入方法も掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
