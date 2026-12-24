---
name: "deployment-harness"
genre: "mcp-server"
url: "https://github.com/dhruvdumra/deployment-harness"
repo: "dhruvdumra/deployment-harness"
license: "Apache-2.0"
stars: 1
language: "Go"
created: "2026-12-10"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 528
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明とQuickstartはリポジトリ記載に基づく。独立した実機検証は未実施。Pre-1.0で破壊的変更があり得るとREADMEに記載。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136021531855847794"]
fetched_at: "2026-12-24T19:27:55.764426+00:00"
---

# deployment-harness

## 出来ること

- Claude Code向けのMCPサーバー `devops-mcp` と承認CLI `devops-approve` を提供。READMEでは、Kubernetesの構造化読み取り・変更提案、環境別ポリシー、変更前のdry runとdiff記録、人間の承認、適用前の再確認、出力の秘匿情報マスキング、追記型JSONL監査ログを説明している。Prometheus・Loki、Markdown runbook、Terraform保存済みplan、GitHub Actions、AWS・GCPの読み取り、Slack bot、評価用シナリオにも対応すると記載。

## 目的・背景

- Claude Codeに汎用Shellを渡さず、構造化ツールと環境別の承認ルールを通してインフラ調査・変更を扱うためのプロジェクト。READMEによると、変更は提案・ポリシー評価・必要な人間承認・適用前の再確認に分かれ、prodでは変更に人間の承認が必要で破壊的変更は拒否される設定例がある。

## 依存関係

- READMEのQuickstart記載: Go 1.25以降、kubectl、Docker、kind、Claude Code。

## 実行条件

- READMEのQuickstartではローカルラボを約5分で構築する手順を案内。`make lab-up` は `kind-dev` と `kind-prod` の2つのkindクラスタを作成し、`make check` は設定・ポリシー・kubectl context・guardrailの状態を確認する。WindowsではClaude CodeがGit Bashでhookを実行すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart手順: `git clone https://github.com/dhruvdumra/deployment-harness && cd deployment-harness`、`make build`、`make lab-up`、`make check`。その後リポジトリ内でClaude Codeを起動し、要求された `devops` MCP serverを承認する。

## 変更履歴

- 2026-12-24: 初回登録
