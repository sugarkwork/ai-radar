---
name: "PR-Agent"
genre: "coding-agent"
url: "https://github.com/The-PR-Agent/pr-agent"
repo: "The-PR-Agent/pr-agent"
license: "MIT"
stars: 17383
language: "Python"
created: "2023-07-05"
updated: "2026-12-30"
forks: 2356
open_issues: 215
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 211906
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/zodchiii/status/2138620015867777077"]
fetched_at: "2027-01-01T04:53:18.004240+00:00"
---

# PR-Agent

## 出来ること

- PRの説明（/describe）、レビュー（/review）、PRに関する質問応答（/ask）などを実行できる。READMEではGitHub、GitLab、Bitbucket、Azure DevOps、Giteaの対応を記載している。

## 目的・背景

- READMEによると、PR-Agentはコミュニティで保守されるQodoのレガシーOSSプロジェクトであり、Qodoの主要なAIコードレビュー製品とは別のプロジェクト。

## 依存関係

- ローカルCLIの例ではPythonパッケージ `pr-agent[github]` とOpenAIキー、GitHubユーザートークンを使用する。GitプロバイダーSDKは任意のextrasとして案内されている。

## 実行条件

- READMEにはGitHub Actions（ubuntu-latest）、ローカルCLI、Docker、self-hosted、webhookの利用形態が記載されている。モデルはOpenAI、Anthropic、Google、DeepSeek、Mistralなど、およびLiteLLM経由で利用可能なモデルを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルCLIの例：`pip install "pr-agent[github]"` を実行し、`OPENAI__KEY` と `GITHUB__USER_TOKEN` を設定して、`pr-agent --pr_url https://github.com/owner/repo/pull/123 review` を実行する。GitHub Actionではワークフローに `the-pr-agent/pr-agent@main` を指定する例がある。

## 変更履歴

- 2027-01-01: 初回登録
