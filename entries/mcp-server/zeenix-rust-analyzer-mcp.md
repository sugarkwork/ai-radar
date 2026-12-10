---
name: "rust-analyzer-mcp"
genre: "mcp-server"
url: "https://github.com/zeenix/rust-analyzer-mcp"
repo: "zeenix/rust-analyzer-mcp"
license: "MIT"
stars: 116
language: "Rust"
created: "2025-08-24"
updated: "2026-10-30"
forks: 23
open_issues: 20
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 369
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:44:10.802339+00:00"
---

# rust-analyzer-mcp

## 出来ること

- 公式READMEでは、rust-analyzerと連携するMCPサーバーとして、シンボル一覧、定義・参照検索、ホバー情報、補完、フォーマット、コードアクション、ファイルまたはワークスペースの診断、リネーム、ワークスペース切り替えを提供すると説明されています。診断では新たに cargo check を実行すると記載されています。これらはREADMEに記載された機能であり、独立した実機検証ではありません。

## 目的・背景

- Rustコードの解析にrust-analyzerをAIアシスタントから利用できるようにするMCPサーバーです。投稿者は型情報の照会などを紹介していますが、READMEで確認できた機能の範囲を上記に記載しました。

## 依存関係

- READMEの前提条件は、PATHから利用できるrust-analyzer、Rust 1.70以上とCargo、Cargo.tomlを含む有効なRustワークスペースです。MCPクライアントとの通信はstdioで行うと記載されています。

## 実行条件

- READMEには、crates.ioから cargo install rust-analyzer-mcp で導入する方法と、リポジトリを取得して cargo build --release でビルドする方法があります。Claude Codeではプロジェクトの .mcp.json またはユーザー設定にサーバー設定を追加し、Claude Desktopでは claude_desktop_config.json に設定を追加する手順が掲載されています。他のMCPクライアントではバイナリを起動する例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：1) rust-analyzerを導入し、Rust 1.70以上とCargoを用意する。2) cargo install rust-analyzer-mcp を実行する。3) Claude CodeまたはClaude DesktopのMCP設定に {"mcpServers":{"rust-analyzer":{"command":"rust-analyzer-mcp"}}} を追加する。4) feature gateを含む解析では、必要に応じて起動引数に --features serde,tokio などを追加する。プロジェクトごとに有効化するfeatureを選ぶようREADMEは説明しています。

## 変更履歴

- 2026-12-10: 初回登録
