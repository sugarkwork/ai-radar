---
name: "Hornbook"
genre: "agent-framework"
url: "https://github.com/robertmeisner/hornbook"
repo: "robertmeisner/hornbook"
license: "MIT"
stars: 102
language: "JavaScript"
created: "2026-11-05"
updated: "2026-12-30"
forks: 6
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 143184
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:37:18.030280+00:00"
---

# Hornbook

## 出来ること

- AI coding agentへタスクを割り当て、作業者とは別のagentによるレビューとプロジェクト独自のテスト・チェックを実行する。タスク、承認、レビュー、受け入れをGitリポジトリに記録し、作業の受け入れや差し戻しは人が判断できる。タスク管理UI、モデル選択、実行ごと・ステップごと・日ごとの支出上限、時間・トークン・費用などの計測機能もREADMEに記載されている。

## 目的・背景

- coding agentへ作業を渡すチームで、独立したレビューとプロジェクトのチェックを経た変更を、人が確認して受け入れるための仕組み。READMEは、作業内容と判断をGit内に記録し、後続のagentや人が参照できることを説明している。

## 依存関係

- READMEのQuickstartではNodeとGitの導入確認を行うと説明されている。AI作業にはClaude CodeまたはCodexのCLI・IDE拡張・ChatGPT desktop appなど、プロジェクトフォルダーでコマンドを実行できるcoding chatを使う手順が示されている。

## 実行条件

- READMEのQuickstartによると、プロジェクトフォルダーでコマンドを実行できるcoding chatが必要。通常のWeb chatや、chatgpt.comから開始したCodex cloud taskではQuickstartを実行できない。NodeとGitがインストールされているか確認する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトフォルダーでClaude CodeまたはCodexなどのcoding chatを開き、README記載の指示文を貼り付ける。Hornbookをプロジェクトの隣にcloneし、`docs/readme-reference.md` の「Start here」に従うよう指示する。セットアップ中にプロジェクトの目的、最初に改善したい点、受け入れ名などを確認する流れがREADMEに記載されている。

## 変更履歴

- 2026-12-31: 初回登録
