---
name: "Hugging Face Skills"
genre: "coding-agent"
url: "https://github.com/huggingface/skills"
repo: "huggingface/skills"
license: "Apache-2.0"
stars: 11574
language: "Python"
created: "2025-11-24"
updated: "2026-12-17"
forks: 841
open_issues: 52
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 21
size_kb: 2194
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Williambtux/status/2131323068643455422"]
fetched_at: "2026-12-27T19:14:17.421616+00:00"
---

# Hugging Face Skills

## 出来ること

- AIエージェント向けに、Hugging Face Hub CLIの利用、AWS/SageMakerの作業、データセット操作、Gradioアプリ構築、モデル学習・評価などのスキルを提供する。各スキルは指示、スクリプト、リソースをまとめたフォルダーで、エージェントが利用するガイダンスをSKILL.mdに記載する。

## 目的・背景

- Hugging Face Hubや機械学習関連のタスクをエージェントが扱えるよう、用途別のスキルをまとめている。READMEでは、クライアントのプラグインマーケットプレイスでHubの基本操作にhf-cliを使い、追加のワークフロースキルは必要に応じて導入またはCLI/MCP連携対応クライアントから発見できるとしている。

## 依存関係

- READMEはスキル形式をAgent Skills標準に準拠すると説明している。個々のスキルの追加要件はREADME本文だけでは網羅されていない。

## 実行条件

- READMEに記載された対応エージェントはClaude Code、Codex、Gemini CLI、Cursor。スキルごとの実行環境や追加依存関係はREADME本文だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは、利用したいスキルをリポジトリのskills/からCodex標準の.agents/skills配置先へコピーまたはシンボリックリンクする。Claude Codeではリポジトリをプラグインマーケットプレイスとして登録し、hf-cliをインストールした後、追加スキルをhf skills add <skill-name>で導入する。Gemini CLIではローカルまたはGitHub URLから拡張機能をインストールする手順がREADMEに示されている。

## 変更履歴

- 2026-12-27: 初回登録
