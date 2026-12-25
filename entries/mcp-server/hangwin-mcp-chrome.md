---
name: "Chrome MCP Server"
genre: "mcp-server"
url: "https://github.com/hangwin/mcp-chrome"
repo: "hangwin/mcp-chrome"
stars: 12603
forks: 1153
open_issues: 246
size_kb: 29346
language: "TypeScript"
created: "2025-06-09"
updated: "2026-01-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2133564811107528738"]
fetched_at: "2026-12-25T06:24:38.753616+00:00"
---

# Chrome MCP Server

## 出来ること

- Chrome拡張機能を通じてMCPクライアントからブラウザーを操作する。READMEにはタブ操作、スクリーンショット、ページ内容の抽出、タブ横断の意味検索、ネットワーク監視、フォーム入力などが挙げられている。既存のChrome設定やログイン状態を利用できると作者は説明している。

## 目的・背景

- 普段使っているChrome環境をAIアシスタントから操作し、ブラウザー上の作業や情報探索を自動化するためのプロジェクト。MCPを介してクライアントと接続する。

## 依存関係

- READMEの前提条件はNode.js 20.0.0以上、pnpmまたはnpm、ChromeまたはChromium。導入時にmcp-chrome-bridgeとChrome拡張機能を使用する。

## 実行条件

- READMEではローカルMCPサーバーとして説明されている。Chromeの拡張機能画面で開発者モードを有効にし、展開済み拡張機能を読み込む。接続方式はStreamable HTTPが推奨され、stdioも案内されている。OSごとの対応範囲は添付READMEでは明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式Releasesから拡張機能を取得する。2. `npm install -g mcp-chrome-bridge` を実行する。3. `chrome://extensions/` で開発者モードを有効にし、Load unpackedから拡張機能フォルダーを選ぶ。4. 拡張機能のConnectを押し、表示される設定をMCPクライアントに追加する。

## 変更履歴

- 2026-12-25: 初回登録
