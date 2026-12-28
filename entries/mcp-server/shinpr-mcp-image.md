---
name: "mcp-image"
genre: "mcp-server"
url: "https://github.com/shinpr/mcp-image"
repo: "shinpr/mcp-image"
license: "MIT"
stars: 214
language: "TypeScript"
created: "2025-08-27"
updated: "2026-12-25"
forks: 50
open_issues: 3
commits_30d: 20
commit_cadence: "daily"
commits_90d: 76
size_kb: 3265
archived: false
flags: ["unverified"]
risk_notes: "READMEは画像プロバイダーとしてGemini、OpenAI、BytePlus Seedreamを記載しているが、投稿にある「Nano Banana 3」のモデル名や無料利用条件は確認できない。各プロバイダーの料金・利用上限はREADMEに記載されていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/flxrnc/status/2131124404356546573"]
fetched_at: "2026-12-28T02:10:02.596744+00:00"
---

# mcp-image

## 出来ること

- Codex、Cursor、Claude CodeなどのMCPクライアントから画像を生成・編集するMCPサーバー。短い依頼に用途に応じた視覚的な指示を加えてから画像モデルへ送る機能をREADMEが説明している。生成画像はディスクに保存され、アシスタントへ返される。

## 目的・背景

- ユーザーの依頼内容を保ちながら、画像の用途に必要な照明、カメラアングル、レイアウトなどの指示を補うことを目的としている。READMEにはプロンプト補強を無効にして元の依頼文を送る設定も記載されている。

## 依存関係

- Node.js 22以降、MCP対応クライアント、画像プロバイダーのAPIキーが必要。README記載のプロバイダーはGemini、OpenAI、BytePlus Seedream。ローカルチェックアウトから使う場合はpnpm installとpnpm run buildの手順がある。

## 実行条件

- MCPクライアントにサーバーを設定し、選択したプロバイダーのAPIキーを環境変数に設定する。GeminiはGEMINI_API_KEY、OpenAIはIMAGE_PROVIDER=openaiとOPENAI_API_KEY、SeedreamはIMAGE_PROVIDER=seedreamとARK_API_KEYを使う。IMAGE_OUTPUT_DIRは出力先で、省略時はサーバーの作業ディレクトリ基準の./output。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以降とMCP対応クライアントを用意し、Gemini、OpenAI、BytePlus SeedreamのいずれかのAPIキーを取得する。2. MCPクライアントの設定にnpx -y mcp-imageとAPIキー、必要ならIMAGE_OUTPUT_DIRを記載する。3. クライアントを再起動し、画像生成または編集を依頼する。編集時は入力画像の絶対パスを指定する。

## 変更履歴

- 2026-12-28: 初回登録
