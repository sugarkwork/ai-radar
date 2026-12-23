---
name: "kagent"
genre: "agent-framework"
url: "https://github.com/kagent-dev/kagent"
repo: "kagent-dev/kagent"
license: "Apache-2.0"
stars: 4809
language: "Go"
created: "2025-01-21"
updated: "2026-12-23"
forks: 999
open_issues: 266
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 47761
archived: false
flags: ["unverified"]
risk_notes: "READMEにはリンク先の導入手順が示されていますが、手順本文は今回の資料に含まれていません。個別の実行条件や依存関係はREADME記載の範囲を超えて確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xGky/status/2135767135217410133"]
fetched_at: "2026-12-23T21:20:07.754443+00:00"
---

# kagent

## 出来ること

- 公式READMEは、kagentをKubernetes上でAIエージェントを構築、デプロイ、管理するためのフレームワークと説明しています。Agentは動作と実行設定をまとめるKubernetesカスタムリソースです。AgentTemplateによる設定共有、複数の実行ハーネス、MCPツール接続、OpenTelemetryトレースにも対応すると記載されています。

## 目的・背景

- READMEでは、Kubernetes APIやkubectlを使った管理、YAMLでの宣言的な定義、バージョン管理やGitOpsによるデプロイを中核の方針として挙げています。投稿者は、エージェントを企業のKubernetes環境でサービスのように運用するための仕組みを提供すると説明しています。この運用効果は投稿者の説明であり、独立した実測結果ではありません。

## 依存関係

- READMEはアーキテクチャ構成要素としてController、UI、エージェントランタイム、Substrate、PostgreSQL、CLIを挙げています。具体的な導入時の依存バージョンや必須構成は、今回確認できたREADME本文には記載されていません。

## 実行条件

- READMEはKubernetes上での利用を前提に説明し、GoまたはPython ADK、Codex、Claude、カスタムランタイムをハーネスとして選択できるとしています。詳細なクラスタ要件や対応バージョンは今回確認できた本文からは分かりません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは「Your first agent」と「Installation guide」をGetting Startedの資料として案内していますが、今回確認できた本文には具体的なインストール・実行コマンドは含まれていません。

## 変更履歴

- 2026-12-23: 初回登録
