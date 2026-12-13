---
name: "skills"
genre: "coding-agent"
url: "https://github.com/vercel-labs/skills"
repo: "vercel-labs/skills"
license: "MIT"
stars: 43529
language: "TypeScript"
created: "2026-01-14"
updated: "2026-12-11"
forks: 3899
open_issues: 824
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3159
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121469583353585687"]
fetched_at: "2026-12-13T19:25:14.732872+00:00"
---

# skills

## 出来ること

- READMEによると、コーディングエージェント向けの再利用可能な指示（skills）を検索、導入、一覧表示、更新、同期、削除できるCLI。複数のエージェントに対応すると記載されている。

## 目的・背景

- エージェントにタスクの進め方を教える再利用可能な指示を、プロジェクトやエージェント間で利用・管理するためのツールとして説明されている。

## 依存関係

- README記載の実行条件はNode.js 22.20以降。

## 実行条件

- READMEは、プロジェクトから `npx skills add vercel-labs/agent-skills` を実行する手順を掲載している。プロジェクト単位の導入が既定で、`-g` を付けると複数プロジェクトで利用できる。実行・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.20以降を用意する。2. プロジェクトで `npx skills add vercel-labs/agent-skills` を実行する。3. 導入するスキルとコーディングエージェントを選ぶ。特定のスキルとエージェントを指定する例として、`npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code` がREADMEに記載されている。

## 変更履歴

- 2026-12-13: 初回登録
