---
name: "MCP Inspector"
genre: "mcp-server"
url: "https://github.com/modelcontextprotocol/inspector"
repo: "modelcontextprotocol/inspector"
license: "unknown"
stars: 11538
language: "TypeScript"
created: "2024-10-03"
updated: "2026-12-21"
forks: 1622
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 44494
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報でunknownです。README記載では、OSキーチェーンが使えない環境ではシークレットが既定で ~/.mcp-inspector/secrets.json に保存され、キーを指定しない場合は暗号化されません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2122337618608431475"]
fetched_at: "2026-12-22T02:42:19.484292+00:00"
---

# MCP Inspector

## 出来ること

- MCPサーバーをWeb UI、CLI、TUIで調査できます。READMEには、サーバーの検査用開発者ツールと説明されています。

## 目的・背景

- MCPサーバーの調査、CLIによる自動化・CI利用、エージェントへのフィードバックに使うツールとして説明されています。投稿者は、接続失敗時の調査やClaude Codeを起動せずに自作サーバーを試す用途を述べています。

## 依存関係

- READMEの開発手順ではNode.js `^22.23.4 || ^24.22.1 || >=26.12.1` が必要です。通常利用時の必要条件は、このREADME抜粋だけでは確認できません。

## 実行条件

- README記載の起動例は `npx @modelcontextprotocol/inspector`（Web UI）、`npx @modelcontextprotocol/inspector --cli`（CLI）、`npx @modelcontextprotocol/inspector --tui`（TUI）です。開発セットアップにはリポジトリルートで `npm install`、続けて `npm run build` とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsが利用できる環境で、Web UIは `npx @modelcontextprotocol/inspector`、CLIは `npx @modelcontextprotocol/inspector --cli`、TUIは `npx @modelcontextprotocol/inspector --tui` を実行します。これらはREADMEに記載された起動例で、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
