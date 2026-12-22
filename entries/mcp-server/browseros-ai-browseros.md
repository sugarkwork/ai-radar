---
name: "BrowserOS neo"
genre: "mcp-server"
url: "https://github.com/browseros-ai/BrowserOS"
flags: ["unverified"]
risk_notes: "READMEによると匿名の利用イベントは送信される。URL・ページ内容・プロンプトは送信しないと説明されている。ログイン情報のインポートやエージェント操作に伴う権限管理の詳細は添付READMEでは不明。"
repo: "browseros-ai/BrowserOS"
stars: 14771
forks: 1617
open_issues: 188
size_kb: 260753
language: "Rust"
created: "2025-05-18"
updated: "2026-12-21"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134519809874505901"]
fetched_at: "2026-12-21T08:59:36.628270+00:00"
---

# BrowserOS neo

## 出来ること

- READMEによると、MCP対応エージェントがログイン済みのブラウザーで操作できる。各エージェントに独立したタブグループを割り当て、操作のライブ確認やセッションの再生を提供する。Claude Code、Codex、Cursor、OpenCode、VS Code、Zedなどへの接続が説明されている。

## 目的・背景

- Chromiumフォークを利用し、既存のログイン状態を必要とするブラウザー作業をエージェントに任せる。READMEではページを短いテキストとして読み取る方式を説明している。性能比較の数値は作者の報告であり、詳細なベンチマークは未公開とされている。

## 依存関係

- MCP対応エージェントとBrowserOS neoが必要。Claude Desktop向けには単一ファイルの拡張、その他のクライアント向けにはエンドポイントURLによる接続方法が案内されている。

## 実行条件

- macOS、Windows、Linux向けの配布リンクが掲載されている。LinuxはAppImageとDEB。セッション、スクリーンショット、履歴はローカルに保存されるとREADMEに記載されている。ライセンスはAGPL-3.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのOS別配布リンクからインストールする。macOSでは `brew tap browseros-ai/tap`、`brew install --cask browseros-neo` も利用できる。2. 必要に応じてChromeからログイン情報などをインポートする。3. neoによる既存エージェントへの自動接続を利用する。4. エージェントにブラウザー作業を指示する。手動接続の案内は https://docs.browseros.com/neo/mcp 。

## 変更履歴

- 2026-12-22: 初回登録
