---
name: "run-gemini-cli"
genre: "coding-agent"
url: "https://github.com/google-github-actions/run-gemini-cli"
repo: "google-github-actions/run-gemini-cli"
license: "Apache-2.0"
stars: 2172
language: "TypeScript"
created: "2025-07-11"
updated: "2026-12-18"
forks: 297
open_issues: 90
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 829
archived: false
flags: ["unverified"]
risk_notes: "READMEはGoogle AI StudioのAPIキーに「generous free-of-charge quotas」があると記載していますが、無料枠の対象モデル・上限・期間・利用条件はこの資料だけでは確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:54:33.265867+00:00"
---

# run-gemini-cli

## 出来ること

- Gemini CLIをGitHub Actionsから実行し、Issueの自動トリアージ、プルリクエストのレビュー、コード分析や変更、IssueやPRコメントからの依頼に利用できる。READMEに記載された機能説明であり、個別の実行結果や品質は確認していない。

## 目的・背景

- Geminiを開発ワークフローに統合し、定期・イベント起動の自動処理と、コメントで依頼するオンデマンドの協業を行うためのGitHub Action。

## 依存関係

- Gemini CLIとGemini APIまたはGoogle Cloud認証を利用する。READMEのクイックスタートではGoogle AI StudioのAPIキーを取得し、GitHub Actionsのリポジトリシークレット `GEMINI_API_KEY` に登録する方法を案内。GitHub CLIなどの外部CLIをツール呼び出しで使う構成にも対応するとREADMEは説明している。

## 実行条件

- GitHubリポジトリのActionsワークフローとして設定する。READMEは事前ビルド済みワークフローを `.github/workflows` にコピーする方法、またはGemini CLIの `/setup-github` を使う方法を案内している。APIキー方式のほか、Google Cloudのロケーション、プロジェクト、サービスアカウント、Workload Identity Federation関連の入力項目も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Gemini APIキーを取得する。2. GitHubリポジトリの Settings > Secrets and variables > Actions に `GEMINI_API_KEY` として登録する。3. Gemini CLIを起動して `/setup-github` を実行するか、READMEの `examples/workflows` にあるワークフローを `.github/workflows` にコピーする。4. IssueやPRを開く、またはコメントで `@gemini-cli /review`、`@gemini-cli /triage` などを依頼する。

## 変更履歴

- 2026-12-24: 初回登録
