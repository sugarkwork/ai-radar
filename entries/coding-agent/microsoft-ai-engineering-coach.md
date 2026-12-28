---
name: "AI Engineer Coach"
genre: "coding-agent"
url: "https://github.com/microsoft/AI-Engineering-Coach"
repo: "microsoft/AI-Engineering-Coach"
license: "MIT"
stars: 4484
language: "TypeScript"
created: "2026-05-06"
updated: "2026-12-23"
forks: 627
open_issues: 79
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 100
size_kb: 10790
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるClaude Codeなど個別ツールの対応状況は、確認できたREADME本文では明記されていません。投稿の「データがクラウドへ送信されない」という説明はREADMEにもありますが、独立した実機検証は未実施です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130908117609136463"]
fetched_at: "2026-12-28T04:28:12.096402+00:00"
---

# AI Engineer Coach

## 出来ること

- 公式READMEによると、ローカルのAIセッションログを読み取り、週次傾向や日別活動、45ルールによる反パターン検出、言語・ワークスペース・モデル・ハーネス別のAI生成コード量、繰り返しプロンプトの検出、コンテキストの健全性確認などを行うダッシュボードです。READMEはデータが端末外へ出ないと説明しています。

## 目的・背景

- AIコーディングアシスタントの利用状況を分析し、改善に使える情報を得るためのツールです。公式READMEは「Analyze your AI coding assistant usage — any harness, one dashboard.」と説明しています。

## 依存関係

- VS Code拡張としてローカルビルドする場合、README記載の前提はVS Code、Node.js、npmです。Dev Containerを使う場合はVS Code、Dev Containers拡張、DockerまたはPodmanが必要です。GitHub Copilotアプリのcanvasとして使う場合はNode.js 22または24がPATH上に必要とされています。

## 実行条件

- マーケットプレイスやGitHub Releasesから直接導入する配布物はなく、READMEではリポジトリを取得してnpm ciとnpm run packageを実行し、生成したVSIXをインストールする手順を案内しています。GitHub Copilotアプリのcanvasとして使う方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルビルドの場合、リポジトリをcloneしてディレクトリへ移動し、npm ci、npm run packageを実行します。生成したVSIXをcode --install-extensionで導入し、コマンドパレットから「AI Engineer Coach: Open Dashboard」を実行します。

## 変更履歴

- 2026-12-28: 初回登録
