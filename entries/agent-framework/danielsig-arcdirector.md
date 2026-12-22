---
name: "ArcDirector"
genre: "agent-framework"
url: "https://github.com/danielsig/ArcDirector"
repo: "danielsig/ArcDirector"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-10-13"
updated: "2026-12-19"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 45
size_kb: 195493
archived: false
flags: ["unverified"]
risk_notes: "LM Studioを使う場合はNode.js 20以上、pnpm、チャットモデルを取得済みのLM Studioが必要とREADMEに記載。ブラウザー内でモデルを動かす代替経路はWebGPUを必要とする。READMEの実行例にあるゲームURLは入力資料で非公開化されており、開けるURLを確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134264993939947917"]
fetched_at: "2026-12-21T20:49:12.054963+00:00"
---

# ArcDirector

## 出来ること

- ブラウザーゲーム向けのNPCエージェント用TypeScriptライブラリ。NPCの目標、所持品、周囲の出来事や記憶などをもとに、モデルが動詞・条件・ループからなるArc（小さなプログラム）を生成し、ArcDirectorがゲーム内の固定間隔で実行する設計。各アクションはホストゲーム側のコードを呼び出し、ゲーム側がルールを管理する。READMEはローカルモデルの利用、複数NPCの制御、記憶・目標・人格などを機能として説明している。

## 目的・背景

- 会話だけで終わるNPCではなく、ゲーム世界に作用する行動を計画・実行するNPCを作るためのライブラリとして紹介されている。モデルの計画をゲーム側のコールバックに接続し、アクションが拒否された場合は理由を渡して別の計画を促す設計。

## 依存関係

- READMEの例示ゲームを動かす手順ではNode.js 20以上、pnpm、LM Studioとダウンロード済みチャットモデルを挙げている。LM Studioを使わずブラウザー内でモデルを実行する場合はWebGPUが必要。ライブラリ自体については「zero rendering dependencies」と記載。

## 実行条件

- LM Studioのローカルサーバーを既定ポート1234で起動し、リポジトリをcloneして `pnpm install`、`pnpm --filter @arc-director/game dev` を実行する手順。起動後にブラウザーでゲームを開くが、提供されたREADME本文ではURLが非公開化されている。自作ゲームへの統合は `arc-director/` をワークスペースに追加し、モデル接続、コールバック定義、キャラクター追加を行い、ゲームループから `tick` を呼ぶと説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. LM Studioのローカルサーバーを既定ポート1234で起動する。
2. `git clone https://github.com/danielsig/ArcDirector.git` を実行し、`cd ArcDirector`、`pnpm install`、`pnpm --filter @arc-director/game dev` の順に実行する。
3. ブラウザーで起動したゲームを開く。READMEに掲載されたURLは提供資料で非公開化されている。
4. 自作ゲームで使う場合は `arc-director/README.md` の手順に従ってモデルとコールバックを接続し、ゲームループから `tick` を呼ぶ。

## 変更履歴

- 2026-12-22: 初回登録
