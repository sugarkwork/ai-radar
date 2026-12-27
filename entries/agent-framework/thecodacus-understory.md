---
name: "understory"
genre: "agent-framework"
url: "https://github.com/thecodacus/understory"
repo: "thecodacus/understory"
license: "Apache-2.0"
stars: 358
language: "TypeScript"
created: "2026-07-09"
updated: "2026-10-15"
forks: 87
open_issues: 17
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 216
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2131540653653852366"]
fetched_at: "2026-12-27T15:00:48.092694+00:00"
---

# understory

## 出来ること

- READMEによると、OKF v0.1準拠のプレーンMarkdownをエージェントの記憶として扱います。MCP server、Web UI、CLIを通じて記憶の検索・追加・更新・保守を行い、Web UIでは知識グラフ表示やエージェントとのチャットも利用できます。複数の独立した記憶をプロファイルとしてホストする機能も記載されています。

## 目的・背景

- READMEでは、エージェントが学んだ事実をMarkdown概念ファイルとして保存し、相互リンクされた知識グラフとして管理する仕組みと説明されています。データを人が読めて、Gitで差分を確認でき、ツール間で持ち運べる形式にする設計です。

## 依存関係

- README記載の構成はpnpm monorepoで、coreにVercel AI SDKのtool loop、serverにExpress、webにVite・React・TypeScript・Tailwindを使用します。外部またはローカルのLLM API endpointを設定して利用します。

## 実行条件

- READMEにはDocker Composeでの起動と、ソースからの起動手順があります。LLM_API_BASE_URL、LLM_API_KEY、LLM_MODELなどを設定し、OpenAI互換またはAnthropic互換APIを利用できます。ローカルllama.cppの例もあります。APIキー等のプロバイダー条件や実際の稼働状況はこのREADME記載の手順だけでは独立確認されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順では、環境変数を設定したdocker-compose.ymlを用意し、`docker compose up -d`を実行します。ソースからは`pnpm install`、`pnpm build`の後に`.env`を設定し、`node packages/server/dist/index.js`を起動します。

## 変更履歴

- 2026-12-27: 初回登録
