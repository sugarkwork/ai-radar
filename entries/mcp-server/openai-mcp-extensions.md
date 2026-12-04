---
name: "OpenAI MCP Extensions"
genre: "mcp-server"
url: "https://github.com/openai/mcp-extensions"
repo: "openai/mcp-extensions"
license: "Apache-2.0"
stars: 1209
language: "TypeScript"
created: "2026-09-29"
updated: "2026-11-10"
forks: 56
open_issues: 13
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 30
size_kb: 72768
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:58:14.782096+00:00"
---

# OpenAI MCP Extensions

## 出来ること

- OpenAI MCP Extensionsは、MCPにChatGPT固有の機能を追加するための拡張仕様とSDKを提供する。READMEでは、サイドバーからのアプリ起動、対応ファイル形式を開いたときの独自ビューア表示、Composerでのプラグインリソース検索とメッセージへの参照追加、サムネイル選択肢を使うフォームを紹介している。TypeScriptとPythonのSDKが案内されている。

## 目的・背景

- 開発者がChatGPTでネイティブ機能のように感じられるプラグインを構築できるよう、MCPにChatGPT固有の機能を追加することを目的としている。

## 依存関係

- READMEはTypeScript SDK「@openai/mcp-extensions」をMCPサーバーとApps向けに、Python SDK「openai-mcp-extensions」をMCPサーバー向けに案内している。その他の依存関係はREADMEから確認できない。

## 実行条件

- README記載のデモを試す手順では、ChatGPTにBits & Bolts Remoteをインストールし、サイドバーのParts LibraryからExtensions walkthroughを開く。SDKの導入先としてMCPサーバーとAppsを挙げている。追加の実行条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codexで「@Plugin Creator」に依頼して、新しいプラグインの作成または既存プラグインの改善を行う。2. 利用環境に合わせてTypeScriptまたはPython SDKをインストールする。3. `docs/spec.md`で対応拡張機能を確認し、`docs/patterns.md`のベストプラクティスを参照する。

## 変更履歴

- 2026-12-04: 初回登録
