---
name: "Agent Development Kit (ADK) for TypeScript"
genre: "agent-framework"
url: "https://github.com/google/adk-js"
repo: "google/adk-js"
stars: 1555
forks: 304
open_issues: 197
size_kb: 16944
language: "TypeScript"
created: "2025-08-14"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:51:38.614698+00:00"
---

# Agent Development Kit (ADK) for TypeScript

## 出来ること

- TypeScriptでAIエージェントの挙動、ツール利用、オーケストレーションをコードで定義できます。READMEは、逐次・並列・ループ・ルーティング型のワークフロー、MCPサーバー接続、Google Search・Google Maps・Vertex AI Search・URL contextの組み込みツール、開発用UIとCLIを機能として挙げています。

## 目的・背景

- READMEでは、単純なタスクから複雑なマルチエージェントシステムまでを構築・デプロイ・統合するための、柔軟でモジュール型のコード中心ツールキットと説明されています。これらはREADMEに記載された機能説明であり、個別環境での動作や効果は確認していません。

## 依存関係

- READMEのQuick Startでは `@google/adk` と開発用の `@google/adk-devtools` をインストールします。Node.jsは20.19以上が前提です。

## 実行条件

- README記載の認証方法は、Google AI StudioのAPIキーを `.env` に設定する方法、またはVertex AI用の環境変数を設定して `gcloud auth application-default login` で認証する方法です。実行例は `npx @google/adk-devtools run agent.ts` と `npx @google/adk-devtools web` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20.19以上の環境で `npm install @google/adk` と `npm install -D @google/adk-devtools` を実行します。
2. READMEにあるいずれかの方法で認証情報を設定します。
3. `agent.ts` に `LlmAgent` を使ったエージェントを定義します。
4. `npx @google/adk-devtools run agent.ts` でCLI実行、または `npx @google/adk-devtools web` で開発UIを起動します。

READMEは、開発ツールを導入していない場合に裸の `npx adk` を使うと、公開レジストリ上の無関係な `adk` パッケージを取得・実行するおそれがあるとして、パッケージ名を指定するよう注意しています。

## 変更履歴

- 2026-12-24: 初回登録
