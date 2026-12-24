---
name: "Ramulus"
genre: "coding-agent"
url: "https://github.com/ramulus-ai/ramulus"
repo: "ramulus-ai/ramulus"
license: "Apache-2.0"
stars: 64
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-24"
forks: 9
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51914
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2136054412019908862"]
fetched_at: "2026-12-24T19:22:32.408812+00:00"
---

# Ramulus

## 出来ること

- 複数のコーディングエージェントをプロジェクト単位で管理し、親エージェントの権限内で子エージェントへ再帰的に作業を委任できます。依存関係をグラフで設定し、独立タスクを並行実行、前提タスクの完了を待つタスクを定義できます。同じリポジトリを編集するエージェントには個別のGit worktreeを割り当てて変更を分けられます。デスクトップ、iOS、Android、Webの各クライアントから同じHost上のプロジェクト、会話、実行中タスクを共有できます。これらは公式READMEに記載された機能説明です。

## 目的・背景

- 公式READMEでは、Ramulusをコーディングエージェントの管理と編成を行う、ローカル優先のワークベンチと説明しています。ファイル、端末、エージェントはHost上で動作し、クライアントを切り替えたり閉じたりしてもタスクはHost上で継続するとしています。

## 依存関係

- npm経由の起動にはNode.js 24.x（24.22.2以降）とtarが必要です。ソースから開発する場合はNode 24.22.2とpnpm 10.28.1を使用するとREADMEに記載されています。

## 実行条件

- プロジェクトを置くコンピューターで `npx --yes --ignore-scripts ramulus-ai` を実行してHostを起動します。フォアグラウンドで起動した場合は、Host稼働中に端末を開いたままにします。別端末を接続する手順として、ramulus.appで「Pair a computer」を選び、Hostからの招待を使う方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 24.22.2以降とtarがある環境で、プロジェクトを置くコンピューターから `npx --yes --ignore-scripts ramulus-ai` を実行します。

## 変更履歴

- 2026-12-24: 初回登録
