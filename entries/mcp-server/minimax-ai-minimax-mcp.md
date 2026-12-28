---
name: "MiniMax-MCP"
genre: "mcp-server"
url: "https://github.com/MiniMax-AI/MiniMax-MCP"
repo: "MiniMax-AI/MiniMax-MCP"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEはツールの利用で費用が発生する可能性を案内していますが、料金や利用上限はこの資料から確認できません。日本語の入出力対応もREADMEでは確認できません。"
stars: 1623
forks: 295
open_issues: 42
size_kb: 186
language: "Python"
created: "2025-04-10"
updated: "2026-11-10"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/achxvi/status/2137571782639099968"]
fetched_at: "2026-12-28T17:18:28.984742+00:00"
---

# MiniMax-MCP

## 出来ること

- MiniMaxのAPIをMCPクライアントから利用し、テキスト音声変換、音声クローニング、音声デザイン、動画生成、画像生成、画像編集などを行うための公式MCPサーバー。READMEにはstdioとSSEの2種類の通信方式が記載されています。

## 目的・背景

- Claude Desktop、Cursor、Windsurf、OpenAI AgentsなどのMCPクライアントからMiniMaxの音声・動画・画像生成APIを利用できるようにするサーバーとして説明されています。機能や効果の説明はREADMEに基づき、独立した実機検証は行っていません。

## 依存関係

- QuickstartではPythonパッケージ管理ツールuvを使い、MCPクライアント設定でuvxからminimax-mcpを起動する手順が示されています。MiniMax APIキーが必要で、APIホストとキーは利用リージョンに合わせる必要があります。

## 実行条件

- READMEのClaude Desktop設定例では、MINIMAX_API_KEYとMINIMAX_API_HOSTを設定します。出力先を指定するMINIMAX_MCP_BASE_PATHと、出力をURLまたはローカル保存にするMINIMAX_API_RESOURCE_MODEも設定例にあります。WindowsでClaude Desktopを使う場合はDeveloper Modeを有効にするよう案内されています。API利用に費用が発生する可能性があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. MiniMaxからAPIキーを取得する。2. uvをインストールする。3. 利用リージョンに対応するAPIキーとホストを選ぶ（Global: https://api.minimax.io、Mainland: https://api.minimaxi.com）。4. Claude Desktopの設定ファイルまたはCursorのMCP設定にREADMEのサーバー設定例を追加し、APIキーなどの環境変数を設定する。

## 変更履歴

- 2026-12-28: 初回登録
