---
name: "StyleKit"
genre: "agent-framework"
url: "https://github.com/AnxForever/stylekit"
repo: "AnxForever/stylekit"
license: "MIT"
stars: 1077
language: "TypeScript"
created: "2026-02-01"
updated: "2026-12-23"
forks: 65
open_issues: 25
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 105511
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:20:05.159469+00:00"
---

# StyleKit

## 出来ること

- WebページをAIで作る際に使える視覚スタイル集。スタイルごとにデザイントークン、コンポーネントコード、AI向けルール、ページのデモを掲載。MCP、Agent Skill、npm CLIで利用でき、shadcnテーマ、Tailwind preset、CSS変数、Figma tokensなどへの利用・出力方法もREADMEに案内されている。

## 目的・背景

- READMEでは、AIへの曖昧な見た目の指示だけでは生成結果に一貫性を持たせにくいという課題に対し、名前付きのスタイル、トークン、制約、サンプルをまとめて提供すると説明している。READMEは、生成物がそのまま本番投入できることを保証せず、統合と完成度は利用者のプロジェクトに依存すると明記している。

## 依存関係

- ローカル開発手順はGit、pnpmを使用。READMEはNext.js 16、TypeScript 5のバッジを掲載している。エージェント連携は、対応クライアントでリモートMCPを接続する方法、Agent Skills対応エージェントへのSkill追加、stdio専用クライアント向けのMCPパッケージ利用を案内している。

## 実行条件

- ローカル開発はリポジトリをcloneし、`pnpm install`、`pnpm dev`を実行する手順。shadcnテーマ追加では、対象プロジェクトに`tsconfig.json`が必要とREADMEに記載。リモートMCPは`https://www.stylekit.top/mcp`をStreamable HTTPで接続でき、READMEでは鍵不要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するリモートMCPクライアントに`https://www.stylekit.top/mcp`を追加し、スタイルやレイアウトを指定してエージェントに依頼する。ローカルで開発する場合は`git clone https://github.com/AnxForever/stylekit.git`、`cd stylekit`、`pnpm install`、`pnpm dev`の順に実行する。既存のshadcnプロジェクトへテーマを追加する例として、`npx shadcn add https://stylekit.top/r/glassmorphism.json`が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
