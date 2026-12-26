---
name: "MCP TypeScript SDK"
genre: "mcp-server"
url: "https://github.com/modelcontextprotocol/typescript-sdk"
repo: "modelcontextprotocol/typescript-sdk"
license: "unknown"
stars: 13996
language: "TypeScript"
created: "2024-09-24"
updated: "2026-12-24"
forks: 2565
open_issues: 631
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 24733
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明はmainブランチのv2が対象。v1.xは別ブランチで、APIや手順を混同しないこと。リポジトリのライセンス欄はunknown。READMEでは新規貢献分をApache-2.0、既存コードをMITとしているため、利用時はLICENSEと対象コードを確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arijitghosh02/status/2124420210182512819"]
fetched_at: "2026-12-26T23:08:53.748126+00:00"
---

# MCP TypeScript SDK

## 出来ること

- TypeScriptでMCPサーバーとクライアントを構築するSDK。サーバー側はtools、resources、prompts、stdioとStreamable HTTP、認証ヘルパーを提供し、クライアント側はtransports、高レベルヘルパー、OAuthヘルパーを提供する。Express、Fastify、Hono、Node.js HTTP向けの任意ミドルウェアもある。

## 目的・背景

- MCP仕様に沿って、LLMとのやり取りそのものと、アプリケーションがコンテキストを提供する仕組みを分けるためのTypeScript SDK。README記載のmainブランチはv2で、2026-07-28のMCP仕様を実装するとされている。

## 依存関係

- サーバーまたはクライアントの基本パッケージはそれぞれ@modelcontextprotocol/server、@modelcontextprotocol/client。ツール・プロンプトのスキーマにはStandard Schema互換ライブラリを利用でき、READMEはZod v4、Valibot、ArkTypeを例示。ミドルウェア利用時は対応するフレームワークも必要。

## 実行条件

- READMEによるとNode.js、Bun、Denoで動作する。インストールはnpm、Bun、Denoの各手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @modelcontextprotocol/server`でサーバーパッケージを導入する。2. `McpServer`を作成し、`registerTool`でツール名、説明、入力スキーマ、処理関数を登録する。3. `StdioServerTransport`を作成し、`server.connect(transport)`で接続する。READMEにはgreetツールの最小例があり、より詳しい手順としてfirst-serverとfirst-clientのチュートリアルを案内している。

## 変更履歴

- 2026-12-26: 初回登録
