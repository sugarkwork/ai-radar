---
name: "TypeSafe AI Playground"
genre: "eval"
url: "https://github.com/TypeSafeAI/typesafe-playground"
repo: "TypeSafeAI/typesafe-playground"
license: "MIT"
stars: 30
language: "TypeScript"
created: "2026-09-16"
updated: "2026-12-08"
forks: 10
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 4606
archived: false
flags: ["unverified"]
risk_notes: "独立したコミュニティプロジェクト。READMEは本番用エージェント基盤ではなく、型付き回答が正しいことを保証するものでもないと説明している。Live Jev機能にはAPIキーが必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131743515868610744"]
fetched_at: "2026-12-27T09:19:14.906823+00:00"
---

# TypeSafe AI Playground

## 出来ること

- Jevを使った分類実験、A/B入力比較、会話ルーティング、文書フィールド抽出、コードポリシー判定、ゲームやシミュレーションを試せる。各ワークスペースの例を編集し、モックまたはLive Jevで評価できる。

## 目的・背景

- TypeSafe AIのJevを使う独立したコミュニティ製プレイグラウンド。READMEは、本番用エージェント基盤ではなく、型付き回答の正しさを主張するものでもないと説明している。

## 依存関係

- Node.js 22.3以上、package.jsonで固定されたpnpm（README記載時点では10.34.5）。Live Jev評価にはTYPESAFE_API_KEYが必要。1Password CLIを使う方法では1Password CLI 2.xも必要。

## 実行条件

- READMEの手順は、リポジトリをcloneし、指定pnpmで依存関係をインストールして.env.localを用意し、pnpm devを実行する流れ。キーなしでも例の閲覧・編集、明示的なモックデモ、ローカルのsolver/simulation経路を利用できる。Live Jev表示の機能は設定済みAPIキーを必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.3以上と指定pnpmを用意し、README記載の手順でclone、pnpm install --frozen-lockfile、cp .env.example .env.localを実行してからpnpm devを起動する。Live Jev評価を使う場合は.env.localにTYPESAFE_API_KEYを設定する。

## 変更履歴

- 2026-12-27: 初回登録
