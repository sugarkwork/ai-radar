---
name: "Clara"
genre: "coding-agent"
url: "https://github.com/sherwinvishesh/clara"
repo: "sherwinvishesh/clara"
license: "Apache-2.0"
stars: 1078
language: "TypeScript"
created: "2026-11-26"
updated: "2026-12-18"
forks: 167
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 63041
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xGky/status/2135727624752071047"]
fetched_at: "2026-12-23T21:13:02.900030+00:00"
---

# Clara

## 出来ること

- 作者の説明では、Claraはソフトウェアチーム向けのプロジェクト管理ツールです。タスク看板をリポジトリ内のMarkdownファイルとして保持し、CLI、Web看板、MCPから扱えます。コーディングエージェントはチケットを取得し、個別のGit worktreeで作業してレビューへ提出します。プロジェクトWikiもチケットやコード等に関連付けて管理すると説明されています。

## 目的・背景

- READMEは、プロジェクト管理とエージェントの作業をリポジトリ内にまとめる目的を掲げています。看板や履歴をGitで扱い、エージェントの作業内容やチェック結果をレビューできる流れを説明しています。情報共有や記憶の維持に関する効果はREADMEにある作者の説明です。

## 依存関係

- READMEの利用手順はnpmパッケージ `clara-ipm` を使い、Node.js 22以降を実行条件として示しています。エージェント連携を利用する場合の個別要件は、READMEの記載範囲では特定できません。

## 実行条件

- README記載の要件はNode.js 22以降です。既存リポジトリでの導入にはnpm、デモには `npx clara-ipm demo` を使う手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デモは `npx clara-ipm demo` で起動します。自分のリポジトリで使う場合は、`npm install --save-dev clara-ipm`、`npx clara init`、`npx clara add "Send sign-in links" --points 3`、`npx clara serve` の順に実行する手順がREADMEにあります。チェックコマンドを実行させる場合は、READMEでは `clara trust` を一度実行する流れも示されています。

## 変更履歴

- 2026-12-23: 初回登録
