---
name: "Narrowband"
genre: "mcp-server"
url: "https://github.com/ashanpicture-hue/narrowband"
flags: ["unverified"]
risk_notes: "元投稿にある圧縮率62%、160文字制限、約2000トークンの上限、Node.jsの最低バージョンは添付READMEでは確認できない。"
repo: "ashanpicture-hue/narrowband"
stars: 60
forks: 0
open_issues: 9
size_kb: 10653
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 52
commits_90d: 52
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/muskmack/status/2133883290469728495"]
fetched_at: "2026-12-23T11:55:54.047272+00:00"
---

# Narrowband

## 出来ること

- stdio MCPプロキシとして tools/list のスキーマを簡略化し、過大な tools/call 応答を制限する。READMEによると、エラー応答、画像、リソースはそのまま通過する。audit でサーバー別の初期トークン量を測定できる。

## 目的・背景

- MCPツール定義や応答によるコンテキスト消費の削減を目的とする。削減量の具体的な実測値は添付READMEに記載されていない。

## 依存関係

- READMEの利用例は npx を使用する。開発手順では pnpm を使用する。Node.jsの最低バージョンは添付READMEでは不明。

## 実行条件

- stdio接続のMCPサーバーを対象とする。Cursor、Windsurf、VS Code、Cline、n8nの設定例がある。READMEによると子プロセスは shell: false で起動され、任意の利用ログはローカルに保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存設定の測定には `npx @narrowband/proxy audit ~/.cursor/mcp.json`。設定を変更する場合は `npx @narrowband/proxy wrap ~/.cursor/mcp.json`。READMEによるとバックアップが保持され、unwrap で元に戻せる。個別サーバーには `npx @narrowband/proxy -- <your server command>` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
