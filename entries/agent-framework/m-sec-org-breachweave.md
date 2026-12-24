---
name: "BreachWeave"
genre: "agent-framework"
url: "https://github.com/m-sec-org/BreachWeave"
repo: "m-sec-org/BreachWeave"
license: "Apache-2.0"
stars: 781
language: "TypeScript"
created: "2026-04-22"
updated: "2026-11-11"
forks: 156
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 33373
archived: false
flags: ["unverified"]
risk_notes: "READMEではmainをCTF向け、pentestブランチを合法な許可を得た侵入テスト向けと説明している。ブランチごとの機能差に注意し、テスト対象への書面による事前許可が必要。README記載の競技成績や機能の効果は独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135631636108611659"]
fetched_at: "2026-12-24T05:23:39.566409+00:00"
---

# BreachWeave

## 出来ること

- READMEによると、Managerが全体を調整し、複数のSolverが異なる方向を並行して探索、Observerが実行状況を監視して軽い修正や状態管理を担う。IdeaとMemoryを分けて方向性と再利用可能な事実・証拠・制約を管理し、終了条件の制御や文脈の圧縮も行うと説明されている。

## 目的・背景

- READMEでは、CTF向けの基礎版と、合法な許可を得た侵入テスト向けの拡張版を案内している。複雑なタスクでの実行経路のずれ、状態の混在、早すぎる終了、文脈の肥大化への対処を目的として説明している。

## 依存関係

- READMEには依存関係の一覧や必要なBunのバージョンは記載されていない。初回起動コマンドとして `bun run install && bun run web` が示されている。

## 実行条件

- READMEに記載された初回起動手順は `bun run install && bun run web`。対応OS、必要なランタイム版、外部サービスなどの条件はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した後、README記載の `bun run install && bun run web` を実行する。READMEではmainをCTF向けの基礎版、pentestブランチを許可済みの侵入テスト向け拡張版として案内している。

## 変更履歴

- 2026-12-24: 初回登録
