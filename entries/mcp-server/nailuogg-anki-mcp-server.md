---
name: "Anki MCP Server"
genre: "mcp-server"
url: "https://github.com/nailuoGG/anki-mcp-server"
repo: "nailuoGG/anki-mcp-server"
license: "unknown"
stars: 259
language: "TypeScript"
created: "2025-02-24"
updated: "2026-12-24"
forks: 38
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 18
size_kb: 30367
archived: false
flags: ["unverified"]
risk_notes: "READMEではAnki、AnkiConnect、Node.js 20.11以降が前提。Anki同期ツールは同期操作を実行し、ローカルとリモートのコレクションを統合または上書きする可能性があるため、confirm:trueを要求すると説明されている。ライセンス欄はGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137213415164940543"]
fetched_at: "2026-12-27T20:01:32.044297+00:00"
---

# Anki MCP Server

## 出来ること

- AnkiConnectを介し、MCPクライアントからAnkiのデッキやタグ、ノートタイプの一覧取得、ノートの作成・一括作成・検索・更新・削除などを行う。AnkiWeb同期を開始するツールも含む。

## 目的・背景

- 学習内容からAnki用のノートやカードを作成し、デッキ管理や復習用コンテンツの整理をLLM連携で行う用途。投稿者は学習内容をカード化してAnkiに追加する使い方を紹介している。

## 依存関係

- README記載の前提はAnki、AnkiConnectアドオン、Node.js 20.11以降。MCPクライアントはstdioサーバーに対応している必要がある。

## 実行条件

- 公開サーバーは`npx --yes anki-mcp-server`で起動し、MCPクライアントの`mcpServers`設定に登録する。AnkiConnectのポートが標準以外の場合は`--port`で指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. AnkiにAnkiConnectアドオンを導入する。2. Ankiを利用できる環境にNode.js 20.11以降を用意する。3. MCPクライアントのstdioサーバー設定に`command: npx`、`args: ["--yes", "anki-mcp-server"]`を登録する。4. クライアントからAnkiのノート作成や検索などを依頼する。

## 変更履歴

- 2026-12-27: 初回登録
