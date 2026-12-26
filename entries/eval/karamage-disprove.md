---
name: "disprove"
genre: "eval"
url: "https://github.com/karamage/disprove"
repo: "karamage/disprove"
stars: 1
forks: 0
open_issues: 0
size_kb: 305
language: "TypeScript"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/twryunosuke/status/2136440824737272084"]
fetched_at: "2026-12-26T22:25:23.827321+00:00"
---

# disprove

## 出来ること

- TypeScript/JavaScript向けのテストライブラリ。プロパティベーステストで入力を生成してコードの反例を探し、続いてインメモリ変異テストでテスト条件が注入した不具合を検出できるか調べます。Vitest、Jest、`node:test`での利用方法をREADMEに掲載しています。これらの機能や所要時間に関する説明はREADMEの作者による記述で、独立した実測結果ではありません。

## 目的・背景

- AIエージェントが実装とテストの両方を作成した場合、テストが通るだけでは不具合を見逃していないか分かりにくい、という課題を扱います。READMEでは、性質を表すテストでコードを試し、変異を加えたコードでもテストが通る場合に弱い性質を見つける、という使い方を説明しています。

## 依存関係

- README記載では実行時依存は`acorn`、利用例と導入手順では`fast-check`を使用します。

## 実行条件

- README記載の対応条件はNode.js 22.12以上、fast-check 4.11以上または5。Vitest、`node:test`、Jestでの利用を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`npm install --save-dev fast-check https://github.com/karamage/disprove/releases/download/v0.1.0/disprove-0.1.0.tgz`で導入します。テスト内で`disprove`を呼び、`given`にfast-checkの入力生成器、`holds`に満たすべき性質を指定します。

## 変更履歴

- 2026-12-26: 初回登録
