---
name: "gemini-mcp"
genre: "mcp-server"
url: "https://github.com/azmym/gemini-mcp"
repo: "azmym/gemini-mcp"
license: "MIT"
stars: 15
language: "Python"
created: "2026-04-17"
updated: "2026-09-22"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7175
archived: false
flags: ["unverified"]
risk_notes: "Antigravityでの互換性はREADMEに明記されていません。MCP対応クライアントとして利用できるかは、対象環境で未確認です。機能や効果の説明はREADME記載に基づき、独立した動作確認ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/zhouuohzz/status/2131262200891269144"]
fetched_at: "2026-12-27T21:11:38.061183+00:00"
---

# gemini-mcp

## 出来ること

- READMEによると、Google AI Studio APIをMCPツールとして公開し、テキスト生成、画像生成、Veo動画生成、音楽生成、音声合成、Deep Research、コード実行、ファイル分析、検索連携などを利用できます。ツールは13個と説明されています。これらはREADME記載の機能で、独立した動作確認はありません。

## 目的・背景

- GeminiなどのGoogleモデルをMCP経由でClaude CodeまたはMCP対応クライアントから呼び出すサーバーとして紹介されています。READMEはGoogle AI Studioをバックエンドとし、Vertex AIアカウントやAnthropic APIキーは不要と説明しています。AntigravityはREADMEに明記されていません。

## 依存関係

- README記載の要件はPython 3.11以降、uv、Google AI Studio APIキーです。導入方法によってClaude CodeへのMCPサーバー登録を行います。

## 実行条件

- APIキーは環境変数GEMINI_API_KEYで設定します。READMEにはuvxでGitHubから導入してClaude Codeに登録する方法、ローカルクローンから実行する方法、単独起動する方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Google AI StudioでAPIキーを取得し、`claude mcp add gemini -s user -e GEMINI_API_KEY=<your-key> -- uvx --from git+https://github.com/azmym/gemini-mcp gemini-mcp`を実行して登録します。その後、`claude mcp list`で接続状態を確認します。

## 変更履歴

- 2026-12-27: 初回登録
