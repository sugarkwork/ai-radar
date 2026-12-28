---
name: "Dokploy MCP Server"
genre: "mcp-server"
url: "https://github.com/Dokploy/mcp"
repo: "Dokploy/mcp"
license: "unknown"
stars: 460
language: "TypeScript"
created: "2025-06-02"
updated: "2026-12-28"
forks: 107
open_issues: 53
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 862
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報でunknown。READMEだけでは利用条件を確定できない。ツール数などのREADME記載は作者側の説明で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ziven_Coder/status/2125555735073575319"]
fetched_at: "2026-12-28T22:46:21.935558+00:00"
---

# Dokploy MCP Server

## 出来ること

- Dokploy APIのエンドポイントをMCPツールとして公開し、MCP対応クライアントからDokployサーバーを操作するためのサーバー。READMEは508ツール・49カテゴリと説明し、プロジェクト、アプリケーション、データベース、バックアップなどを例示している。

## 目的・背景

- MCP対応クライアントからDokploy APIを利用できるようにする。

## 依存関係

- README記載の要件はNode.js 18以上またはDocker、MCPクライアント、稼働中のDokployサーバー。設定にはDokploy URLとAPIキーを環境変数で指定する。

## 実行条件

- READMEではCursor、VS Code、Claude Desktopなどの設定例を掲載。npxで起動する構成のほか、Dockerのstdio・HTTP構成も説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `claude mcp add dokploy-mcp -- npx -y @dokploy/mcp` を実行し、`DOKPLOY_URL` と `DOKPLOY_API_KEY` を環境変数または設定ファイルに指定する。

## 変更履歴

- 2026-12-28: 初回登録
