---
name: "Connect to local MCP servers"
genre: "mcp-server"
url: "https://modelcontextprotocol.io/docs/develop/connect-local-servers"
published: "2026-07-28"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/arijitghosh02/status/2124420210182512819"]
fetched_at: "2026-12-26T23:07:39.472314+00:00"
---

# Connect to local MCP servers

## テーマ

- Claude DesktopにローカルのMCP Filesystem Serverを接続する設定手順。

## 著者の主張

- MCPサーバーを接続すると、Claude Desktopからファイルやディレクトリの読み取り、作成、移動・改名、検索を利用でき、ファイル操作ごとに利用者の承認を求めると公式ドキュメントは説明している。

## 裏取り・注意点

- 公式手順はClaude Desktopの設定画面からDeveloper > Edit Configを開き、claude_desktop_config.jsonにmcpServers設定を追加して再起動する流れ。例ではnpxで@modelcontextprotocol/server-filesystem@2.4.1を起動し、アクセスを許可するディレクトリを引数に指定する。Node.js 24以降が必要と記載。Claude Desktopの対応OSはmacOS、Windows、Linux。ドキュメント記載の機能・承認動作は著者側の説明であり、この候補の実機動作や実用性は独立確認していない（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Model Context Protocol公式ドキュメント: Connect to local MCP servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

## 変更履歴

- 2026-12-26: 初回登録
