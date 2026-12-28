---
name: "Talk to Figma MCP"
genre: "mcp-server"
url: "https://github.com/grab/cursor-talk-to-figma-mcp"
repo: "grab/cursor-talk-to-figma-mcp"
license: "MIT"
stars: 7186
language: "JavaScript"
created: "2025-03-16"
updated: "2026-07-26"
forks: 816
open_issues: 104
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7423
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:18:30.293516+00:00"
---

# Talk to Figma MCP

## 出来ること

- README記載のMCPツールでFigma文書・選択範囲・ノード情報の取得、注釈の読み書き、フレームやテキスト等の作成、テキスト・レイアウト・スタイルの変更、ノードの移動・複製・削除、コンポーネント情報やインスタンス上書きの取得・適用、画像等への書き出しができる。MCPサーバーとFigmaプラグインはWebSocket経由で通信する。

## 目的・背景

- READMEでは、AIエージェント（Cursor、Claude Code）とFigma間でデザインを読み取り、プログラムから変更するMCP連携として説明されている。

## 依存関係

- READMEの手順ではBun、Cursor、Figmaが必要。MCPサーバー、WebSocketサーバー、Figmaプラグインを起動・接続する。

## 実行条件

- READMEの基本手順はBunを導入し、`bun setup`、`bun socket`を実行してMCPをCursorのアクティブプロジェクトに設定する。Figmaでプラグインを起動し、`join_channel`でWebSocketチャンネルに接続してからCursor経由でMCPツールを使う。Windows + WSLではREADMEにBunのPowerShell導入方法と、`src/socket.ts`のホスト名設定変更が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Bunを導入し、リポジトリで`bun setup`を実行、別途`bun socket`でWebSocketサーバーを起動する。Figmaプラグインをコミュニティページから導入するかローカルでリンクし、Figmaで実行してチャンネルに参加する。CursorからMCPツールを利用する。

## 変更履歴

- 2026-12-28: 初回登録
