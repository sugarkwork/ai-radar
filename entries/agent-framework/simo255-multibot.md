---
name: "multiBot"
genre: "agent-framework"
url: "https://github.com/simo255/multiBot"
repo: "simo255/multiBot"
license: "MIT"
stars: 73
language: "Shell"
created: "2026-09-02"
updated: "2026-09-02"
forks: 17
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 28
archived: false
flags: ["unverified"]
risk_notes: "記載された構成・対応CLI・セットアップ手順は公式READMEの説明に基づきます。実用性や再現性は独立に確認していません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:17:02.284077+00:00"
---

# multiBot

## 出来ること

- READMEによると、multiBotはGrokを調整役として使い、Cursor、grok-build、Antigravity、OpenAI Codex、Claude Code、OpenCodeなどのCLIを子エージェントとして起動し、作業を委任する構成です。Grok側はオーケストレーションのみを担い、推論とツール利用はCLIサブプロセスで行うと説明されています。

## 目的・背景

- READMEは、Grok Botから目的別の子エージェントを作成し、CLIごとのルールに従って作業させるためのテンプレートとワークフローを提供すると説明しています。

## 依存関係

- README記載の要件は、CreateAgent（cursor namespace）を備えたGrok Botと、利用するCLIです。列挙されたCLIはCursorのagent、grok-agent、agy、codex exec、claude -p、opencode runです。

## 実行条件

- READMEには、Grok Bot内で使う手順のほか、手動導入として `git clone https://github.com/simo255/multiBot.git` と `cd multiBot && ./install.sh` が記載されています。各CLIのインストール例もREADMEのRequirementsにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに記載された手順：Grok Botテンプレートをインポートして `/setup-multibot` と送信するか、リポジトリをcloneして `./install.sh` を実行します。次にmultiBotという名前のGrok Botを作成し、`/setup-multibot` を実行します。その後、例として「Create a Cursor CLI bot that manages my calendar and email」と依頼します。READMEによると、multiBotがCLI種別と目的を尋ね、CreateAgentを通じて子エージェントを準備します。

## 変更履歴

- 2026-12-19: 初回登録
