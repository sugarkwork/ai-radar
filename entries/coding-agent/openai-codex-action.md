---
name: "Codex GitHub Action"
genre: "coding-agent"
url: "https://github.com/openai/codex-action"
repo: "openai/codex-action"
stars: 1340
forks: 198
open_issues: 90
size_kb: 17214
language: "JavaScript"
created: "2025-10-01"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 16
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134559931152163048"]
fetched_at: "2026-12-21T07:09:28.519814+00:00"
---

# Codex GitHub Action

## 出来ること

- GitHub ActionsからCodexを実行し、CLIのインストールとResponses API用プロキシの設定を行う。READMEにはPRの変更をレビューし、結果を別ジョブでコメントとして投稿する例がある。

## 目的・背景

- CIでCodexを利用しながら、ファイルシステムやネットワークの権限を制御するためのAction。レビュー結果の投稿権限をCodex実行ジョブから分離する構成が示されている。

## 依存関係

- GitHub Actions、Codex CLI、Responses API用プロキシを使用する。APIキー認証ではGitHub ActionsのSecretを利用する。OpenAIのOIDC認証ではサービスアカウントとIDプロバイダーの設定が必要。

## 実行条件

- READMEの例はubuntu-latestを使用。新規ワークフローではpermission-profileを推奨。実行にはpromptかprompt-fileの一方を指定する。OIDCにはid-token: writeが必要で、APIキーやエンドポイントの上書きと併用できない。v1.14までのリリースはgithub-oidc入力に非対応と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ActionsのSecretにOPENAI_API_KEYを登録する。
2. ワークフローでactions/checkoutを実行する。
3. openai/codex-action@v1を指定し、openai-api-keyに${{ secrets.OPENAI_API_KEY }}、permission-profileに:workspace、promptに作業指示を設定する。
4. 結果を投稿する場合はREADMEの例に従い、final-messageを別ジョブへ渡す。

## 変更履歴

- 2026-12-22: 初回登録
