---
name: "shadcn-ui-mcp-server"
genre: "mcp-server"
url: "https://github.com/Jpisnice/shadcn-ui-mcp-server"
repo: "Jpisnice/shadcn-ui-mcp-server"
license: "MIT"
stars: 3138
language: "TypeScript"
created: "2025-04-07"
updated: "2026-10-03"
forks: 322
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 6724
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2125613298498605557"]
fetched_at: "2026-12-28T22:48:49.773258+00:00"
---

# shadcn-ui-mcp-server

## 出来ること

- AIアシスタントからshadcn/ui v4のコンポーネントソース、デモ、利用例、依存関係などのメタデータ、ブロック実装を参照できるMCPサーバー。READMEではReact、Svelte、Vue、React Nativeをサポートすると説明されている。stdio、Streamable HTTP（`/mcp`）、dualの各トランスポートモードが記載されている。

## 目的・背景

- 投稿者は、AIがshadcn/uiのコンポーネントコードを誤ったバージョン向けに生成することがあるとして、コンポーネントソースや使用例、依存情報をMCP経由で参照する用途を紹介している。複数フレームワークとページブロックにも対応するという説明は投稿者の紹介であり、独立した動作確認は行っていない。

## 依存関係

- README記載ではMCP TypeScript SDK v2を使用。GitHub API利用にはレート制限があり、GitHub APIトークンは高い上限を得るための推奨設定とされている。

## 実行条件

- READMEのQuick Startは`npx @jpisnice/shadcn-ui-mcp-server`。GitHubトークンなしの場合は60リクエスト/時、トークン利用時は5000リクエスト/時とREADMEに記載されている。HTTPモードは`node build/index.js --mode http --port 7423`、Docker Composeは`docker-compose up -d`の例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactを既定設定で起動する場合は`npx @jpisnice/shadcn-ui-mcp-server`。フレームワークは`--framework svelte`、`vue`、`react-native`などで指定できる。HTTPモードでは`node build/index.js --mode http --port 7423`を実行する。GitHub APIトークンの設定や各クライアントへの接続方法はREADMEのGetting Started／Integration文書を参照。

## 変更履歴

- 2026-12-28: 初回登録
