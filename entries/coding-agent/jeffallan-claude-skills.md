---
name: "Jeffallan/claude-skills"
genre: "coding-agent"
url: "https://github.com/Jeffallan/claude-skills"
repo: "Jeffallan/claude-skills"
license: "MIT"
stars: 12786
language: "Python"
created: "2025-10-20"
updated: "2026-12-23"
forks: 1280
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20487
archived: false
flags: ["unverified"]
risk_notes: "元投稿は67 Skillsと紹介している一方、確認したREADMEのヘッダーは71 Skillsと記載。投稿時点とREADMEの版の違いかは確認できない。READMEにはv0.7.1の表示があるが、更新欄の最新説明はv0.7.0。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2123258064786911577"]
fetched_at: "2026-12-24T14:46:18.362425+00:00"
---

# Jeffallan/claude-skills

## 出来ること

- READMEでは、Claude Code向けの開発Skillsとワークフローを提供すると説明している。例として、rubricによるspecのチェックやレビュー、チケット・トラッカー連携、コードベースのintake、テストを先に作るチケット実行などを挙げている。READMEのヘッダーには71 Skills・13 Workflowsとある。

## 目的・背景

- READMEは、開発作業をspec、ticket、reviewなどの段階に分け、Claude CodeのSkills、agents、コマンドで支援するプロジェクトとして説明している。

## 依存関係

- READMEによると、workflow commandsにはuvと`.claude/workflow-config.json`が必要。READMEは設定wizardが設定ファイルの作成を提案すると説明している。

## 実行条件

- READMEに掲載のQuick Startでは、Claude Code上で`/plugin marketplace add jeffallan/claude-skills`を実行し、続けて`/plugin install fullstack-dev-skills@fullstack-dev-skills`を実行する。ほかの導入方法はQuick Start Guideを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeでREADME記載の2つのpluginコマンドを順に実行する。workflow commandsを使う場合はuvと`.claude/workflow-config.json`が必要とREADMEにある。

## 変更履歴

- 2026-12-24: 初回登録
