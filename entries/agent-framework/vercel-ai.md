---
name: "Vercel AI SDK"
genre: "agent-framework"
url: "https://github.com/vercel/ai"
repo: "vercel/ai"
license: "unknown"
stars: 28772
language: "TypeScript"
created: "2023-05-23"
updated: "2026-12-28"
forks: 6098
open_issues: 2061
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 523698
archived: false
flags: ["unverified"]
risk_notes: "README lists Node.js 22+ and npm or another package manager. README does not establish the repository license; measured license is unknown. Model availability, API credentials, and provider costs depend on the selected gateway or provider and were not verified here. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xxxdemo9/status/2130587226425774193"]
fetched_at: "2026-12-28T17:50:02.843784+00:00"
---

# Vercel AI SDK

## 出来ること

- READMEでは、AIモデル向けTypeScript APIとして、構造化出力、複数ステップのツール実行、ストリーミング、embedding・reranking・画像生成・音声生成・文字起こし・動画生成・リアルタイム音声を挙げています。ToolLoopAgentやgenerateText/streamTextの例も掲載されています。

## 目的・背景

- Node.jsスクリプト、バックエンドAPI、マルチステップのagent、フルスタックWebアプリでAIモデルを扱うためのライブラリとREADMEは説明しています。Vercel AI Gateway経由のモデル利用と、各providerの専用パッケージによる直接接続を案内しています。

## 依存関係

- README記載の例では、構造化出力やツール入力スキーマにZodを使用しています。必要に応じてproviderパッケージ（例: @ai-sdk/openai、@ai-sdk/anthropic、@ai-sdk/google）やUIパッケージを追加します。全機能に共通する依存一覧はREADMEに示されていません。

## 実行条件

- READMEはローカル開発環境にNode.js 22以上とnpmまたは別のパッケージマネージャーが必要としています。Gateway利用例ではAI_GATEWAY_API_KEYまたはVercel上のOIDC認証に言及しています。直接接続時の認証設定や各providerの利用条件は、ここに添付されたREADMEだけでは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順は `npm install ai`。利用例では `generateText` を `ai` からimportし、モデル名とpromptを渡します。Coding Agent用skillの追加例として `npx skills add vercel/ai` も記載されています。

## 変更履歴

- 2026-12-28: 初回登録
