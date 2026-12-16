---
name: "100x Engineer Skill"
genre: "coding-agent"
url: "https://github.com/DeadInternetStudios/100x-engineer-skill"
repo: "DeadInternetStudios/100x-engineer-skill"
license: "MIT"
stars: 7460
language: "JavaScript"
created: "2026-11-23"
updated: "2026-12-16"
forks: 538
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15630
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132721818696032572"]
fetched_at: "2026-12-16T15:30:18.740127+00:00"
---

# 100x Engineer Skill

## 出来ること

- 公式READMEによると、100xはコーディングエージェントに作業を計画・実装させ、機能を試し、動かなければ作業を続けさせるためのスキル。作者は、実行後に`.100x/REPORT.html`を開いて、機能、スクリーンショット、実行したチェック、レビュー内容を確認できると説明している。これらはREADMEに記載された機能・作者の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEでは、複雑な開発作業の仕上げで、見た目だけでは分からない不具合の確認や修正に時間がかかることを背景として挙げている。作者は100xのワークフローを、テスト対象を決める計画、リスクのある部分を試す実装、別モデルによるレビュー、証拠を示す報告として紹介している。

## 依存関係

- READMEのバッジにはNode.js 22以上とある。README本文は個別の依存パッケージを列挙していない。

## 実行条件

- READMEはmacOS、Linux、Windows向けのインストール手順を案内し、プロジェクト内で一度セットアップを実行するよう説明している。通常の実行には数時間かかると作者は記載。初回の確認用に、独立レビューを省略する約15分の`/100x-mockup`も案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、対応OS向けの固定リリースをインストールする。プロジェクトを対応エージェントで開き、セットアップを一度実行する。README記載の呼び出し例は、Claude Code等で`/100x-setup`、Codexで`$100x-setup`、Piで`/skill:100x-setup`、OpenCodeとWindsurfで`@100x-setup`。その後、実装したい作業を自然文で依頼する。例：`/100x Let me compare any stock with the S&P 500 in my stock market research app`。固定リリースの取得確認を含むインストール詳細はREADMEからリンクされた別資料にあり、ここではその手順を確認していない。

## 変更履歴

- 2026-12-16: 初回登録
