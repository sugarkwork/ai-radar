---
name: "Nano-Banana MCP Server"
genre: "mcp-server"
url: "https://github.com/ConechoAI/Nano-Banana-MCP"
repo: "ConechoAI/Nano-Banana-MCP"
license: "MIT"
stars: 245
language: "JavaScript"
created: "2025-09-04"
updated: "2025-11-04"
forks: 94
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 84
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "README内のclone先とサポート先が対象のConechoAI/Nano-Banana-MCPではなくclaude-code/nano-banana-mcpになっており、リポジトリ情報が不整合です。 確認結果（公式READMEとの相違）: 対象はConechoAI/Nano-Banana-MCPですが、READMEのローカル開発手順とサポート欄はclaude-code/nano-banana-mcpをclone先・サポート先として記載しています。 READMEのローカル開発手順では別リポジトリ「claude-code/nano-banana-mcp」をcloneするよう記載されています。対象リポジトリとの関係はREADMEだけでは確認できません。機能説明はREADME上の記載で、独立した動作確認はありません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:49:01.401121+00:00"
---

# Nano-Banana MCP Server

## 出来ること

- READMEでは、テキストからの画像生成、既存画像の編集、直前の画像への反復編集、複数の参照画像を使ったスタイル指定を提供すると説明されています。これらはREADME記載の機能で、独立した動作確認はありません。

## 目的・背景

- Gemini 2.5 Flash Image APIをMCP経由で利用し、対応クライアントから画像生成・編集を行うためのサーバーとして紹介されています。

## 依存関係

- README記載の開発技術はTypeScript、Node.js、Zod、Google GenAI、MCP SDKです。依存パッケージの正確な一覧やバージョンは、提示されたREADME本文から確認できません。

## 実行条件

- READMEではNode.js 18.0.0以上、Google AI StudioのGemini APIキー、Claude Code・CursorなどのMCPクライアントを要件として挙げています。APIの料金や利用上限はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Google AI StudioでGemini APIキーを取得します。2. 利用するMCPクライアントの設定に、`npx nano-banana-mcp`と`GEMINI_API_KEY`を指定します。3. クライアントから画像生成や編集を依頼します。READMEにはAPIキーを環境変数で設定する例と、ツールから設定する方法が記載されています。

## 変更履歴

- 2026-12-29: 初回登録
