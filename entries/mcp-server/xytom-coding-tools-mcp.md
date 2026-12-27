---
name: "Coding Tools MCP"
genre: "mcp-server"
url: "https://github.com/xyTom/coding-tools-mcp"
repo: "xyTom/coding-tools-mcp"
license: "Apache-2.0"
stars: 1300
language: "Python"
created: "2026-05-21"
updated: "2026-12-22"
forks: 234
open_issues: 26
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 36
size_kb: 2714
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Plus契約で追加サービス不要」という利用条件は、READMEの記載だけでは確認できない。READMEはChatGPTがコネクター設定から接続できると説明しているが、契約条件は示していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2137252421902422288"]
fetched_at: "2026-12-27T19:04:10.246458+00:00"
---

# Coding Tools MCP

## 出来ること

- READMEでは、MCPクライアントからファイル読み取り・検索、複数ファイルへのパッチ、コマンド実行、対話型セッション、Git操作を扱えると説明している。既定カタログはsafe/trustedモードで18ツール、dangerousモードで19ツールを公開すると記載。

## 目的・背景

- 既存のAIチャットやエージェントからコードベースを操作できるようにする、モデル中立のMCPコーディングランタイムとして紹介されている。ワークスペース境界と権限モードを設け、コマンドやファイル操作を制御する設計。READMEはLinuxのLandlockによる追加のファイルシステム制限にも触れ、完全なOSサンドボックスではないため、信頼できない作業にはDockerまたはVMを使うよう説明している。

## 依存関係

- README記載ではサーバーはPython 3.11以上で、PyPIから利用する。npmパッケージはuvまたはpipx経由で起動する薄いランチャー。

## 実行条件

- READMEのQuickstartでは `uvx coding-tools-mcp --stdio --workspace /path/to/repo` または `npx coding-tools-mcp --stdio --workspace /path/to/repo` で起動し、クライアント設定にMCPサーバーを登録する手順を示している。safeモードが既定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例: `uvx coding-tools-mcp --stdio --workspace /path/to/repo`。その後、クライアントのMCP設定に `command: uvx` と `args: ["coding-tools-mcp", "--stdio", "--workspace", "/path/to/repo"]` を登録する。

## 変更履歴

- 2026-12-27: 初回登録
