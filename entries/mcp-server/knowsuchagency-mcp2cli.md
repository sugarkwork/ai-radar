---
name: "mcp2cli"
genre: "mcp-server"
url: "https://github.com/knowsuchagency/mcp2cli"
repo: "knowsuchagency/mcp2cli"
license: "MIT"
stars: 2463
language: "Go"
created: "2026-03-09"
updated: "2026-12-24"
forks: 199
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35999
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2136165114411892921"]
fetched_at: "2026-12-24T20:22:16.087870+00:00"
---

# mcp2cli

## 出来ること

- READMEでは、MCPサーバー、OpenAPI仕様、GraphQLエンドポイントをコード生成なしで実行時にCLIとして利用できると説明している。ツール一覧・検索・呼び出し、HTTP/SSE接続、OAuth認証、環境変数やファイルからのシークレット読み込みの例がある。

## 目的・背景

- APIやMCPサーバーの機能を、個別のCLIコードを生成せずコマンドラインから呼び出すためのツールとしてREADMEに記載されている。AIコーディングエージェント向けのインストール可能なskillも同梱するとREADMEは説明している。

## 依存関係

- Goから導入する場合はGo 1.26以降が必要。pip/uv向けwheelにはGo実行ファイルが含まれ、READMEによればGoコンパイラとPython依存関係は不要。

## 実行条件

- README記載の事前ビルド対象はLinux（glibc 2.17以降またはmusl 1.2以降）、macOS 12以降、Windowsで、各OSのx86-64およびARM64。接続先や認証方式により、API URL、認証情報、OAuthの設定が必要になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Go 1.26以降なら `go install github.com/knowsuchagency/mcp2cli/v4@v4.4.7` で導入し、`mcp2cli --mcp https://mcp.example.com/sse --list` でMCPツールを一覧表示できる。ツール呼び出し例は `mcp2cli --mcp https://mcp.example.com/sse search --query "test"`。pip/uvでは `pip install mcp2cli` または `uvx mcp2cli --help` の例が掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
