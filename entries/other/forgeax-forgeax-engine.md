---
name: "ForgeAX Engine"
genre: "other"
url: "https://github.com/ForgeAX/forgeax-engine"
repo: "ForgeAX/forgeax-engine"
stars: 171
forks: 21
open_issues: 9
size_kb: 480834
language: "TypeScript"
created: "2026-10-15"
updated: "2026-11-28"
archived: false
license: "Apache-2.0"
commits_30d: 25
commits_90d: 55
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/CY160909/status/2126473899529392260"]
fetched_at: "2026-11-28T19:33:52.925618+00:00"
---

# ForgeAX Engine

## 出来ること

- READMEでは、WebGPUによる描画、ECS、物理演算、アニメーション、入力、音声、ネットワーク同期、アセット取り込み、AI向けデバッグ機能、CLIでの作成・実行・検査・パッケージ化を紹介しています。Web、WeChat Mini Game、Steam、Steam Deck、Switch、Kubeeを対象プラットフォームとして挙げています。

## 目的・背景

- AIエージェントを主な利用者として設計したTypeScript製ゲームエンジンです。READMEは、ゲーム開発作業の検証、失敗診断、修復を行いやすくする設計方針と機能を説明しています。効果の説明は配布者による記述です。

## 依存関係

- README記載の前提はNode.js 22.13.0以上、pnpm 12.10.1（Corepack経由）、Bun 1.2.0以上、WebGPU対応ブラウザー（最新のChromeまたはEdge）です。

## 実行条件

- プロジェクト作成にはNode.jsとpnpmを用意し、`npm install -g @forgeax/engine@next`でEngineを導入します。続けて`forgeax project new my-game --template game-3d`、`cd my-game`、`forgeax dev start`を実行します。READMEは`game-3d`を三人称視点の参照テンプレート、`empty`を最小構成として説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
npm install -g @forgeax/engine@next
forgeax project new my-game --template game-3d
cd my-game
forgeax dev start
```

## 変更履歴

- 2026-12-04: 初回登録
