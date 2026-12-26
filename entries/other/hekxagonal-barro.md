---
name: "Barro"
genre: "other"
url: "https://github.com/Hekxagonal/barro"
repo: "Hekxagonal/barro"
license: "Apache-2.0"
stars: 3
language: "Rust"
created: "2026-12-14"
updated: "2026-12-26"
forks: 0
open_issues: 1
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 10372
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136703558791918056"]
fetched_at: "2026-12-26T22:34:24.224269+00:00"
---

# Barro

## 出来ること

- 部位や半径、滑らかな接合をテキストで記述し、有機形状を生成するRust製のヘッドレスエンジン。README記載のv0.1.0では、球・楕円体・カプセル・スイープ・ブレンド、変形や表面ブラシ、MCPのeval/view/inspect/history/export、四方向レンダー、造形チェック、STL・3MF・GLB・OBJへの書き出しに対応。

## 目的・背景

- READMEでは、v1の焦点をMCP経由のエージェント操作による3Dプリント向け部品としている。形状を頂点から直接作るのではなく、部位や意図からSDFを使って表面を計算する設計と説明されている。

## 依存関係

- README記載のnpmパッケージ経由の実行にはNode.js 18以上が必要。Node.jsを使わない場合はリリース配布物を取得するか、Rustのcargoでbarro-mcpとbarro-cliをインストールする手順が記載されている。

## 実行条件

- Windows x64、Linux x64、macOS arm64/x64向けの事前ビルドバイナリが各リリースに含まれるとREADMEに記載。MCPクライアントではstdioサーバーとして登録し、例ではClaude Codeから `npx -y barro-mcp --viewer` を起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、MCP登録に `claude mcp add barro -- npx -y barro-mcp --viewer`、CLI実行に `npx -y -p barro-mcp barro run scene.barro --view out.png` を使う。シーンを作成し、形状と高さを指定してエージェントに依頼する流れが示されている。

## 変更履歴

- 2026-12-26: 初回登録
