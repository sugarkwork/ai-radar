---
name: "cdk-skills"
genre: "coding-agent"
url: "https://github.com/go-to-k/cdk-skills"
repo: "go-to-k/cdk-skills"
license: "MIT"
stars: 15
language: "TypeScript"
created: "2026-05-18"
updated: "2026-12-14"
forks: 0
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 115
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/365_step_tech/status/2123761767499333839"]
fetched_at: "2026-12-25T23:30:03.816041+00:00"
---

# cdk-skills

## 出来ること

- AWS CDKの単体テストについて、スナップショット、Fine-grained assertions、バリデーションをどの場面で使うかをCoding Agentに判断させるSkillを収録しています。判断フロー、コードパターン別の例、アンチパターンを含みます。

## 目的・背景

- AWS CDK開発時の単体テストの使い分けを支援するための、AIコーディングエージェント向けSkills集です。READMEは元記事としてAWS Builders' Flashの記事を挙げています。

## 依存関係

- READMEに明記された依存関係の情報はありません。

## 実行条件

- READMEによると、SKILL.md形式（YAML frontmatterと本文）に対応するエージェントで利用できます。Claude Code Plugin、GitHub CLI v2.90.0以降の`gh skill`、Vercel Labsの`npx skills`による導入手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/plugin marketplace add go-to-k/cdk-skills`の後に`/plugin install aws-cdk-unit-testing@cdk-skills`を実行します。GitHub CLIでは`gh skill install go-to-k/cdk-skills aws-cdk-unit-testing`、npx skillsでは`npx skills add go-to-k/cdk-skills --skill aws-cdk-unit-testing`で個別Skillを導入できます。

## 変更履歴

- 2026-12-25: 初回登録
