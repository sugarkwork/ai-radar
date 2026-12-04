---
name: "Agent Harness Kit"
genre: "coding-agent"
url: "https://github.com/RolePlayingTech/agent-harness-kit"
repo: "RolePlayingTech/agent-harness-kit"
license: "MIT"
stars: 14
language: "JavaScript"
created: "2026-10-20"
updated: "2026-12-02"
forks: 1
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 156
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:16:57.404544+00:00"
---

# Agent Harness Kit

## 出来ること

- リポジトリをスキャンし、利用者への質問で不足する判断を補い、`.harness/spec.json`を作成する。仕様から`AGENTS.md`、`CLAUDE.md`、skillsなどを生成し、`check`でリポジトリや仕様との整合性を確認する。READMEではCodex、Claude Code、Cursor、および`AGENTS.md`を読むツールに対応すると説明されている。

## 目的・背景

- 汎用的な指示書を推測で作るのではなく、実際に検出したコマンドと利用者の判断を記録し、生成物の理由を説明して変更後の整合性も確認することを目的とする。READMEは、小規模な使い捨てスクリプトや、既存の短い`AGENTS.md`で十分なリポジトリでは不要な場合があるとしている。

## 依存関係

- READMEによると、単一のNode.js CLIで、実行時依存関係はない。利用にはNode.js 20以降とgitが必要。

## 実行条件

- 既存リポジトリのルートで実行する。READMEは作業を先にcommitまたはstashするよう案内している。`design`はスキャン後に質問し、`.harness/spec.json`を保存する。`build --dry-run`で書き込み予定の差分を確認し、`build`でファイルを書き込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで`npx github:RolePlayingTech/agent-harness-kit design`を実行して仕様を作成し、`npx github:RolePlayingTech/agent-harness-kit build --dry-run`で書き込み差分を確認する。その後`npx github:RolePlayingTech/agent-harness-kit build`で生成し、`npx github:RolePlayingTech/agent-harness-kit check`で整合性を確認する。

## 変更履歴

- 2026-12-04: 初回登録
