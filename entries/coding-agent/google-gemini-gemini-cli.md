---
name: "Gemini CLI"
genre: "coding-agent"
url: "https://github.com/google-gemini/gemini-cli"
repo: "google-gemini/gemini-cli"
flags: ["unverified"]
risk_notes: "README によると、無料の個人利用と Google AI Pro / Ultra は対象外で、Gemini 4 以降向けには最適化されていません。利用可能な契約・モデル条件を確認してください。"
stars: 109535
forks: 15069
open_issues: 785
size_kb: 106301
language: "TypeScript"
created: "2025-04-17"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 81
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:46:56.977050+00:00"
---

# Gemini CLI

## 出来ること

- コードベースへの質問や編集、新しいアプリの生成、自然言語でのデバッグ、プルリクエスト確認や複雑なリベースなどの作業自動化を行うターミナルエージェントです。MCP サーバーとの接続や、スクリプトからの非対話実行もREADMEに記載されています。

## 目的・背景

- READMEでは、Google Cloud 上の Gemini Code Assist Standard / Enterprise または Code Assist for GitHub を利用する組織向けのオープンソースエージェントとして説明されています。無料の個人利用、Google AI Pro / Ultra、および Gemini 4 以降向けには適さない旨が記載されています。

## 依存関係

- READMEには npm、Homebrew、MacPorts、Anaconda 経由のインストール方法があります。Anaconda の例では nodejs 環境を作成して npm からインストールします。

## 実行条件

- Google アカウント認証、Gemini API キー、または Vertex AI の認証方法が記載されています。組織の有料 Code Assist ライセンスを使う例では GOOGLE_CLOUD_PROJECT を設定します。利用可能な認証方法やモデルは契約・設定に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では `npx @google/gemini-cli` で起動できます。Google アカウントでの認証例は `gemini`、API キー利用例は `GEMINI_API_KEY` を設定してから `gemini` を実行します。

## 変更履歴

- 2026-12-04: 初回登録
