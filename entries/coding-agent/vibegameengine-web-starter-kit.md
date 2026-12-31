---
name: "Three.js Game Starter Kit"
genre: "coding-agent"
url: "https://github.com/vibegameengine/web-starter-kit"
repo: "vibegameengine/web-starter-kit"
license: "unknown"
stars: 153
language: "Python"
created: "2026-07-04"
updated: "2026-11-11"
forks: 29
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55684
archived: false
flags: ["unverified"]
risk_notes: "READMEの「10 roles」と「72 composable skills」はプロジェクトの記載。本文後半の一覧には「70 agent skills」とあり、skills数の表記が一致しないため確定できない。README記載の5.2 MB→0.7 MBもプロジェクトの例示で、独立測定ではない。リポジトリのライセンスは取得済み情報でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138228615133188314"]
fetched_at: "2026-12-31T00:46:55.418765+00:00"
---

# Three.js Game Starter Kit

## 出来ること

- READMEでは、Vite 8・React 19・TypeScript・Three.jsを使うブラウザーゲーム向けスターターと説明している。コーディングエージェント向けの役割・スキル、Blenderのモデリング、マテリアル、照明、リギング、書き出しを扱う同梱ワークフロー、GLB/glTFのテクスチャ変換やジオメトリ・アニメーション圧縮、FBXからGLBへのビルド時変換、import graphをたどるプリローダー、実行時のinstancingなどを記載。READMEのインポート例は `import npc from './npc.glb?texture=1024&albedo&meshopt'`。リグ付きキャラクターの5.2 MBから0.7 MBへの縮小はREADMEが示すプロジェクト例で、独立測定ではない。

## 目的・背景

- READMEは、エージェント主導でブラウザーゲームを作るため、アーキテクチャ、役割、スキル、アセットパイプライン、UI部品、検証ワークフローを備えた土台として紹介している。Blender関連スキルはRobLe3/cc-blender-skill由来とREADMEに記載されている。

## 依存関係

- READMEの構成記載はVite 8、React 19、TypeScript、Three.js。GLB/glTF処理にはglTF-Transformを挙げている。READMEは `npm install` を導入手順として示す。

## 実行条件

- README記載の起動・操作は `npm install` の後に `npm run dev`。ビルドは `npm run build`。READMEはブラウザーゲーム用のViteベース構成として説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEに従い `npm install` を実行し、`npm run dev` で開発サーバーを起動する。エージェント向けの開始案内としてREADMEは `AGENTS.md` を読み、関連するroleとskillsを選ぶ手順を記載。

## 変更履歴

- 2026-12-31: 初回登録
