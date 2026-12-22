---
name: "COG Second Brain"
genre: "agent-framework"
url: "https://github.com/huytieu/COG-second-brain"
repo: "huytieu/COG-second-brain"
license: "MIT"
stars: 1607
language: "Python"
created: "2025-10-15"
updated: "2026-12-22"
forks: 204
open_issues: 4
commits_30d: 24
commit_cadence: "daily"
commits_90d: 29
size_kb: 1241
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:29:35.009572+00:00"
---

# COG Second Brain

## 出来ること

- READMEでは、MarkdownファイルとAIエージェントを使う「self-evolving second brain」と説明されている。49個のスキル、6個のワーカー、4個の検証エージェントを含む構成や、知識の記録・整理、チーム情報の集約、プロダクト管理ワークフロー向けのスキルが紹介されている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは「Cognition + Obsidian + Git」を掲げ、知識をMarkdownファイルとして扱い、GitやiCloudと同期できる構成を説明している。データベースやベンダーロックインを避けることを設計上の狙いとしている。

## 依存関係

- READMEではClaude Code、Antigravity、Cursor、Kiro、Gemini CLI、OpenAI Codexなどのエージェント環境を案内し、Markdownを読める他のエージェントも対象としている。利用する環境に応じて、README記載のスキル配置先や設定ファイルをエージェントが参照する。

## 実行条件

- READMEのQuick Startでは、リポジトリをcloneしてディレクトリに移動し、利用するエージェントで「Run onboarding」などを実行する手順が示されている。Claude Codeプラグイン、Codexプラグイン、skills.sh経由の導入方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/huytieu/COG-second-brain.git` を実行する。 2. `cd COG-second-brain` で移動する。 3. 使用するエージェントでREADMEの表にあるオンボーディング操作を実行する。たとえばClaude Codeでは「Run onboarding」、Gemini CLIでは `/onboarding` と案内されている。READMEは約2分で準備できると述べているが、所要時間は独立に確認していない。

## 変更履歴

- 2026-12-22: 初回登録
