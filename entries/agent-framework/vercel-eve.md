---
name: "eve"
genre: "agent-framework"
url: "https://github.com/vercel/eve"
repo: "vercel/eve"
license: "Apache-2.0"
stars: 6354
language: "TypeScript"
created: "2026-06-16"
updated: "2026-12-31"
forks: 727
open_issues: 551
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 214188
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAIの失敗分析・改善案生成機能は、添付されたREADMEでは確認できません。READMEが説明するのは、ファイルシステムを中心に構成するAIエージェント用フレームワークです。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138413624540680541"]
fetched_at: "2026-12-31T01:43:52.524644+00:00"
---

# eve

## 出来ること

- READMEでは、エージェントの指示、ツール、スキル、MCP・OpenAPI連携、サブエージェント、メッセージチャネル、スケジュールをファイルで構成するフレームワークとして説明されています。初期化、モデル指定、TypeScriptのツール定義、Web Chat追加の例も掲載されています。

## 目的・背景

- エージェントの主要な機能を慣例的なファイル配置に置き、プロジェクトを確認・拡張・運用しやすくすることを目的としてREADMEで紹介されています。

## 依存関係

- READMEの例では eve と zod をインポートしています。生成プロジェクトの依存関係全体は、添付READMEだけでは確認できません。

## 実行条件

- READMEには `npx eve@latest init my-agent` で初期化し、生成後に `npm run dev` でエージェントを起動する例があります。ローカル開発はブラウザーでのサインインなしで可能と記載されています。必要なNode.js等のバージョン条件はREADMEに記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx eve@latest init my-agent` を実行してプロジェクトを生成します。2. `agent/instructions.md` に指示を書きます。3. 必要に応じて `agent/tools/` に `defineTool` を使ったツールを追加し、`agent/agent.ts` でモデルを設定します。4. `npm run dev` で起動します。

## 変更履歴

- 2026-12-31: 初回登録
