---
name: "Zotero MCP"
genre: "mcp-server"
url: "https://github.com/54yyyu/zotero-mcp"
repo: "54yyyu/zotero-mcp"
license: "MIT"
stars: 6682
language: "Python"
created: "2025-03-22"
updated: "2026-12-22"
forks: 548
open_issues: 118
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17663
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137213415164940543"]
fetched_at: "2026-12-27T20:01:18.808097+00:00"
---

# Zotero MCP

## 出来ること

- Zoteroの研究ライブラリをAIアシスタントに接続し、タイトル・著者・タグ・コレクション・全文・意味検索、メタデータやPDF本文の閲覧、ページ範囲・ページ画像の取得、注釈、論文やファイルの追加、コレクション・タグ管理、重複統合を行う。MCPサーバー、zotero-cliとエージェントスキル、Zotero内のチャットプラグインという3つの利用経路がREADMEに案内されている。

## 目的・背景

- Zoteroの研究ライブラリをClaude、ChatGPTなどのAIアシスタントやZotero内のチャットから検索・参照・整理できるようにする、独立したコミュニティ製プロジェクト。READMEはZoteroとの提携・承認関係がないと明記している。

## 依存関係

- Python 3.10以上。基本機能は `zotero-mcp-server` パッケージをインストールして利用する。意味検索、PDFレイアウト・ページ画像、Scite連携は任意の追加機能として別途インストールできる。

## 実行条件

- README記載の最短手順は、`uv tool install zotero-mcp-server` または `pip install zotero-mcp-server` で導入し、Zotero 7以降の設定でローカルAPI通信を許可して、利用するクライアントへ接続する方法。書き込みはZotero 10以降では一度ローカル認可し、旧バージョンではWeb APIキーとライブラリIDを設定する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上の環境で `uv tool install zotero-mcp-server` または `pip install zotero-mcp-server` を実行。2. Zotero 7以降で Settings → Advanced → Allow other applications on this computer to communicate with Zotero を有効化。3. `zotero-mcp setup` などREADME記載の方法で対応クライアントへ接続する。書き込みを使う場合はZotero 10以降で `zotero-mcp authorize-local` を実行して認可するか、旧版ではAPIキーとライブラリIDを設定する。

## 変更履歴

- 2026-12-27: 初回登録
