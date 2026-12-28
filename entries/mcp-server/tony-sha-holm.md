---
name: "Holm"
genre: "mcp-server"
url: "https://github.com/tony-sha/holm"
repo: "tony-sha/holm"
license: "MIT"
stars: 4
language: "Rust"
created: "2026-12-20"
updated: "2026-12-27"
forks: 1
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15424
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xuliang198241/status/2137247138266399129"]
fetched_at: "2026-12-28T01:16:25.941626+00:00"
---

# Holm

## 出来ること

- SwiftUIとRustで構成された、Claude Code、Codex、Cursor、Claude Desktop向けのローカルMCP UIシェル。READMEは、ローカルstdio MCPサーバー経由でネイティブSwiftUIパネルや永続ワークスペースを提供し、A2UI描画、構造化された承認、コード差分表示などに使えると説明している。MCPツールや`ui://`アプリ、44種のネイティブプリミティブを掲げている。

## 目的・背景

- READMEによると、端末のスクロール表示や使い捨てWebViewに視覚QA、構成図、タイミング情報、コード差分、構造化承認を詰め込まず、ネイティブパネルと永続ワークスペースで扱うことを目指す。機能・効果はREADMEの説明に基づき、独立した動作検証は行っていない。

## 依存関係

- ソースからビルドする場合、README記載の前提条件はRust stable（rustfmt、clippy、Apple向けターゲットを含む）とXcode 16以降／Swift 6。MCP接続例では`npx -y holm-mcp`を使う方法と、アプリ同梱CLIを直接指定する方法が示されている。

## 実行条件

- README記載の主対象はApple silicon搭載macOS 15以降。iOS 18以降のXcodeコンパニオンも記載されている。Androidはv1.0.0プレビューのままと説明されている。MCPサーバーはローカルstdioで動作し、READMEは外部MCPパネルやA2UI描画などがモデルAPIキーなしで使える一方、アプリ内AI ShaperにはBYOKプロバイダーまたはローカルOllamaが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHomebrew Cask手順は`brew install --cask tony-sha/tap/holm`でアプリとCLIを導入し、Claude Codeには`claude mcp add holm -- npx -y holm-mcp`で接続する。Codex、Cursor、Claude Desktop向けにはMCP設定例として`command: "npx"`、`args: ["-y", "holm-mcp"]`が示されている。ソースビルドでは`./scripts/bootstrap-env.sh`、`./scripts/build-xcframework.sh`、`./scripts/run-macos.sh`の順に実行する手順がある。

## 変更履歴

- 2026-12-28: 初回登録
