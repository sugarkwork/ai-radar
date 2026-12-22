---
name: "Crane"
genre: "mcp-server"
url: "https://github.com/crane-casa/crane"
repo: "crane-casa/crane"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿ではHTML・Markdown・リンク出力をCrane 0.1の機能として記載しているが、READMEはそれらをmainのnightlyのみとし、0.1.0には含まれないとしている。 投稿ではHTML・Markdown出力などをCrane 0.1の機能として記載しているが、READMEによるとそれらはmainのnightlyのみで、0.1.0には含まれない。投稿者の記載とREADMEの版の違いに注意。"
stars: 52
forks: 3
open_issues: 330
size_kb: 371853
language: "Zig"
created: "2025-11-11"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134996054470697382"]
fetched_at: "2026-12-22T02:56:53.898559+00:00"
---

# Crane

## 出来ること

- 公式READMEによると、CraneはZig製のヘッドレスWebプラットフォームエンジンで、DOM、HTML解析、CSSカスケード、Fetch（HTTP/1.1・HTTP/2）、WebSocket、Service Workers、IndexedDBなどを実装し、V8 15.7を使用する。CDPと内蔵MCPサーバーを備える。0.1.0にはレイアウトとピクセル描画がなく、HTML・Markdown・リンク出力などREADME記載の一部機能はmainのnightlyのみ。

## 目的・背景

- READMEは、ページのピクセル描画を行わずにWebプラットフォーム機能を提供するエンジンとして説明している。Linuxでのメモリ使用量やchrome-devtools-mcpとの比較値はREADME掲載のプロジェクト側の測定結果であり、ここでは独立に再測定していない。

## 依存関係

- READMEによると、配布CLIは外部ライブラリをバイナリに組み込み、システムのCライブラリを読み込む。macOSではシステムフレームワークも使用する。ソースビルドには指定バージョンのZigが必要。

## 実行条件

- README記載の対応環境はmacOS 13以降（Apple silicon・Intel）と、glibc 2.31以降のLinux（x86_64・arm64）。ソースビルドにはZig 0.17.1-dev+77c319a0f0が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、macOSまたはLinuxで `curl -fsSL https://raw.githubusercontent.com/crane-casa/crane/main/install | bash` を実行してインストールする。起動例は `crane https://example.com`。MCPサーバーとしてのClaudeへの登録例は `claude mcp add crane -- crane --mcp`。これらはREADMEに掲載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録
