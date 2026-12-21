---
name: "pretrain-index"
genre: "mcp-server"
url: "https://github.com/Sudhendra/pretrain-index"
repo: "Sudhendra/pretrain-index"
license: "unknown"
stars: 1064
language: "TypeScript"
created: "2026-12-19"
updated: "2026-12-21"
forks: 299
open_issues: 1
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 3252
archived: false
flags: ["unverified"]
risk_notes: "収録件数、出典の検証状況、性能や実用性はREADME上のプロジェクト側の説明であり、独立には確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/rS_alonewolf/status/2134791455889621111"]
fetched_at: "2026-12-21T04:05:36.376402+00:00"
---

# pretrain-index

## 出来ること

- READMEによると、事前学習手法のMarkdownインデックスとlite-graphを提供し、ローカルCLI、REST API、MCP（stdioおよびStreamable HTTP）から検索や手法の取得、スタック確認、系譜追跡、症状診断、レシピ比較などを行える。READMEは354件の手法仕様、1,450件の関連エッジ、1,104件の一次資料を収録すると説明している。これらの件数と機能説明はプロジェクト側の記述である。

## 目的・背景

- READMEでは、事前学習技術を規模・モダリティ・最適化軸などで整理し、一次資料への参照とエビデンス区分を伴う形で、エージェントが検索・比較できるようにすることを掲げている。

## 依存関係

- ローカル実行にはNode.js 22.12以上が必要とREADMEに記載されている。READMEはNode.js組み込みのnode:sqliteを使い、ネイティブビルド不要と説明している。

## 実行条件

- README記載のQuickstartは、リポジトリ内でnpm install後、npm run check、npm test、npm run verify:sourcesを実行し、npm startで起動する手順。ローカルMCPはnpm --prefix /path/to/pretrain-index run --silent mcpを使う設定例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.12以上を用意し、リポジトリでnpm install、npm run checkを実行する。MCPクライアントから使う場合は、READMEの設定例に従ってcommandをnpm、argsを["--prefix", "リポジトリのパス", "run", "--silent", "mcp"]に設定する。リモート接続先としてREADMEはhttps://pretrain-index.pages.dev/mcpを案内している。

## 変更履歴

- 2026-12-21: 初回登録
