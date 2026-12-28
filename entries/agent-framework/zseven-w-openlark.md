---
name: "OpenLark"
genre: "agent-framework"
url: "https://github.com/ZSeven-W/openlark"
repo: "ZSeven-W/openlark"
license: "unknown"
flags: ["unverified"]
risk_notes: "投稿にあるCursor・Claude Code・Codexとの接続後に設計規範を常時適用する手順、各アプリの機能範囲、自己ホストの料金条件は、確認できたREADME部分では明記されていません。本文にはREADMEで確認できた機能だけを記載してください。 GitHub APIでライセンスを確認できていません。"
stars: 133
forks: 26
open_issues: 3
size_kb: 103670
language: "Rust"
created: "2026-11-03"
updated: "2026-12-28"
archived: false
commits_30d: 63
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Leviwoyun/status/2130584553446097197"]
fetched_at: "2026-12-28T17:50:44.651591+00:00"
---

# OpenLark

## 出来ること

- 公式READMEによると、OpenLarkは文書、表計算、スライド、画板・マインドマップ、OpenPencil設計稿、Wiki・Noema記憶などを備える協業オフィススイートです。設計稿は文書内の`.op`ブロックと独立Studio間で双方向同期すると説明されています。自己ホスト、CLI、MCP Serverも案内されています。

## 目的・背景

- 公式READMEは、自己ホスト可能な協業環境として紹介しています。知識庫・Noema記憶や設計稿機能も同じ製品に含まれます。

## 依存関係

- READMEには、デスクトップとサーバーの起動にCargoコマンドを使う例、Docker Composeによる起動例、CLIの`cargo install --path crates/openlark-cli`が掲載されています。内部構成としてRust、`wgpu`/`winit`を用いる`jian` UIツールキット、Axum、SQLite WALなどが記載されています。

## 実行条件

- READMEはmacOS・Windows・Linuxのデスクトップ、iOS・Android・HarmonyOS、Webを対応先として掲げています。ソースからの起動例はCargoを使用します。デスクトップクライアントは既定でクラウドサービスへ接続し、組み込みサーバーとローカルSQLiteを使う例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README掲載の例: `cargo run --release -p openlark-desktop`でデスクトップクライアントを起動できます。CLI/MCPを使う場合は`cargo install --path crates/openlark-cli`の後、`openlark mcp --transport stdio`を実行する例があります。

## 変更履歴

- 2026-12-28: 初回登録
