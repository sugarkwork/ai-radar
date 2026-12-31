---
name: "Conductor"
genre: "agent-framework"
url: "https://github.com/microsoft/conductor"
repo: "microsoft/conductor"
license: "MIT"
stars: 538
language: "Python"
created: "2026-02-02"
updated: "2026-12-31"
forks: 93
open_issues: 16
commits_30d: 77
commit_cadence: "daily"
commits_90d: 100
size_kb: 21232
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138042433934172443"]
fetched_at: "2026-12-31T21:53:55.231905+00:00"
---

# Conductor

## 出来ること

- YAMLでマルチエージェントのワークフローを定義し、GitHub Copilot、Anthropic Claude、Claude Agent SDK（experimental）、NousResearch Hermes（experimental）、Azure Container Appsのsandbox実行（experimental）などを利用できます。エージェントの並列実行、サブワークフロー、条件付きルーティング、シェルコマンドやMCPツールを使うステップ、人間の判断を待つゲート、Webダッシュボード、TUIを備えるとREADMEに記載されています。

## 目的・背景

- コードレビュー、調査後の統合、計画後の実装などのマルチエージェント処理を、YAMLファイルで定義し、再利用・バージョン管理できるようにするCLIです。READMEは、ルーティングをテンプレートと式評価で行い、オーケストレーションの判断にLLMを使わない設計を説明しています。

## 依存関係

- READMEにはPython 3.12以上とuvの利用が記載されています。ワークフローで選ぶプロバイダーや追加機能に応じた個別の依存条件は、このREADME抜粋からは確認できません。

## 実行条件

- READMEの導入手順はmacOS/LinuxとWindows PowerShellを案内しています。Windows ARM64ではx64版Pythonを使うよう記載があります。インストーラーはuvを確認し、未導入ならインストールすると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows PowerShell向けクイックインストールは `irm https://aka.ms/conductor/install.ps1 | iex` です。インストール後は `conductor run workflow.yaml` でワークフローを実行します。READMEには手動導入として `uv tool install git+https://github.com/microsoft/conductor.git` も掲載されています。

## 変更履歴

- 2026-12-31: 初回登録
