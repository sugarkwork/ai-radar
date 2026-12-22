---
name: "pi-background-tasks"
genre: "coding-agent"
url: "https://github.com/ismailsaleekh/pi-background-tasks"
repo: "ismailsaleekh/pi-background-tasks"
stars: 50
forks: 50
open_issues: 26
size_kb: 3984
language: "TypeScript"
created: "2026-05-26"
updated: "2026-11-18"
archived: false
license: "ISC"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134544417801273831"]
fetched_at: "2026-12-21T07:41:30.835915+00:00"
---

# pi-background-tasks

## 出来ること

- READMEによると、Piから名前付きShellタスクを起動し、会話を続けながら完了通知と保存された出力を取得できる。bg_delegateは読み取り・検索・一覧取得に限定した子Agentを起動し、bg_resultは結果のハッシュを検証する。Fusionは複数モデルの候補生成、評価、統合を行うと説明されている。

## 目的・背景

- 長時間のビルドや調査中もPiの会話を継続するための拡張。READMEでは通常のShellタスク、調査委譲、用途を限定した複数モデルの統合を区別している。

## 依存関係

- Pi Coding AgentとNode.js 22.19.0以上。Claude向けの既定のサニタイズには外部サニタイザー依存がないとREADMEは説明している。

## 実行条件

- Piが拡張を初期化した後に利用する。SDK組み込みではbindExtensions()の呼び出しと再読み込み後の再バインドが必要。通常の/bgタスクは再読み込み時に終了し、同一プロセス内で継続させる場合は--survive-reloadを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-background-tasks@latest` でインストールする。
2. プロジェクトでPiを起動し、`/bg --name "Typecheck watch" npm run typecheck -- --watch` を実行する。
3. `/jobs` でタスクを一覧表示する。
4. `/logs <task-id> 20000` で出力を取得する。
5. 調査を委譲する場合はbg_delegateにname、prompt、capability（inspect）を渡し、完了後にbg_resultへtaskIdとdelivery（inline）を渡す。

## 変更履歴

- 2026-12-22: 初回登録
