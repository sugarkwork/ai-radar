---
name: "ClawSweeper"
genre: "coding-agent"
url: "https://github.com/openclaw/clawsweeper"
flags: ["unverified"]
risk_notes: "OpenClawのホスト版は第三者向け無料レビューを提供しない。自己ホスト時の詳細な依存バージョンや必要権限は添付READMEからは確定できない。"
repo: "openclaw/clawsweeper"
stars: 2015
forks: 324
open_issues: 34
size_kb: 549509
language: "TypeScript"
created: "2026-04-23"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:10:07.321946+00:00"
---

# ClawSweeper

## 出来ること

- 定期実行やGitHubイベントでIssue・PRをレビューし、項目ごとのMarkdownレポートと更新可能なレビューコメントを生成する。重複候補の調査、保守担当者向けラベルの同期、条件を満たすクローズ提案の適用に対応する。

## 目的・背景

- OpenClaw関連リポジトリのレビュー backlog を整理するためのボット。READMEによると、Codexは提案を作成し、GitHubへの変更直前に状態・ラベル・差分などを再確認する。

## 依存関係

- GitHub Actions、GitHub CLI、Codex、設定したモデルサービスを利用する構成が記載されている。公開状態の保存にはCloudflare Worker、Durable Objects、R2を使用する。GitHub AppのWebhookは任意。

## 実行条件

- 独自プロジェクトでは自分の組織にフォークして配置し、対象リポジトリを設定する。OpenClaw運営のインスタンスは第三者向け公開レビューサービスではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 独自組織にフォークして自己ホストし、対象リポジトリを設定する。ローカルのブランチレビューにはREADME記載の `pnpm local-review` を使用する。セットアップ詳細は CONTRIBUTING.md を参照する。

## 変更履歴

- 2026-12-25: 初回登録
