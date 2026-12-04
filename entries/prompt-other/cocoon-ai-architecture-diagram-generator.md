---
name: "Architecture Diagram Generator"
genre: "prompt-other"
url: "https://github.com/Cocoon-AI/architecture-diagram-generator"
repo: "Cocoon-AI/architecture-diagram-generator"
license: "MIT"
stars: 7672
language: "HTML"
created: "2025-12-22"
updated: "2026-05-13"
forks: 587
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 473
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Y0urDumble/status/2120197632500887856"]
fetched_at: "2026-11-30T00:31:38.434086+00:00"
---

# Architecture Diagram Generator

## 出来ること

- READMEによると、Claude向けのスキルを使い、システム構成の説明からダークテーマのHTMLアーキテクチャ図を生成します。出力は単体HTMLで、Copy／PNG／PDFの出力ボタンを含むと説明されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- 構成図のデザイン作業を簡略化し、チャットで構成要素やレイアウトを反復修正できるようにすることを目的としています。

## 依存関係

- Claudeのスキルとして利用します。READMEはスキルZIPにSKILL.mdとresources/template.htmlが含まれる構成を案内しています。

## 実行条件

- Claude.aiで使う場合、Code Executionを有効にしてカスタムスキルをアップロードする必要があるとREADMEに記載されています。利用可能プランや組織設定の条件はREADMEの記載時点の案内です。Claude Code CLIではスキルディレクトリへの展開手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、1) architecture-diagram.zipを取得、2) Claude.aiのCustomize → Skillsからアップロードして有効化、3) 構成の説明を入力し、スキルを使って図を作るようClaudeに依頼、です。コードベースの分析を別のAIに依頼して構成説明を用意する方法も紹介されています。

## 変更履歴

- 2026-12-04: 初回登録
