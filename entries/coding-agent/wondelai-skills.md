---
name: "Wondel.ai Agent Skills"
genre: "coding-agent"
url: "https://github.com/wondelai/skills"
repo: "wondelai/skills"
license: "MIT"
stars: 4024
language: "Shell"
created: "2026-01-29"
updated: "2026-12-25"
forks: 393
open_issues: 11
commits_30d: 28
commit_cadence: "daily"
commits_90d: 36
size_kb: 4046
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/opensourcelab9/status/2136650713413611619"]
fetched_at: "2026-12-26T05:01:12.178524+00:00"
---

# Wondel.ai Agent Skills

## 出来ること

- 公式READMEによると、ベストセラー書籍や業界スタイルガイドをもとにした52のフレームワーク系スキルと、15のメタスキルを収録。14のガイド付き進行スキルは段階ごとに判断事項を質問し、進行状況をプロジェクトのdocs/に保存する。hillclimbは成果物やインターフェースを関連フレームワークに照らして0〜10点で評価し、改善と再評価を行う。

## 目的・背景

- READMEでは、ビジネス、マーケティング、UX、コーディングの作業に、書籍やスタイルガイド由来のフレームワークをエージェントで利用するためのスキル集として説明されている。

## 依存関係

- READMEには、Claude Codeのプラグインマーケットプレイス、skills.sh経由のnpxコマンド、CodexやGemini CLIなどの導入手順が掲載されている。個々のスキルの追加依存関係は、ここで確認できるREADMEの範囲では不明。

## 実行条件

- READMEはClaude、Claude Code、Claude Cowork、Codex、Cursor、OpenClaw、Hermes Agentなど、agentskills.io互換エージェントを対象としている。各エージェント向けの導入例が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/plugin marketplace add wondelai/skills`でマーケットプレイスを追加し、`/plugin install product-strategy@wondelai-skills`のようにコレクションを導入する。READMEにはskills.sh、Codex、Gemini CLIなどの手順もある。

## 変更履歴

- 2026-12-26: 初回登録
