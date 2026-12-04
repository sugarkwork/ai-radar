---
name: "Mesh Avatar Studio"
genre: "3d-motion"
url: "https://github.com/shinshin86/mesh-avatar-studio"
repo: "shinshin86/mesh-avatar-studio"
license: "MIT"
stars: 2621
language: "TypeScript"
created: "2026-10-04"
updated: "2026-11-22"
forks: 282
open_issues: 0
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 51288
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/shinshin86/status/2120277800183841109"]
fetched_at: "2026-11-30T15:35:36.893928+00:00"
---

# Mesh Avatar Studio

## 出来ること

- 1枚のイラストから、まばたき・発話・顔の向き・呼吸・髪の揺れを表現する2Dメッシュアバターを作成できます。ローカル編集画面ではパーツの点をドラッグして調整し、プレビューを確認できます。Liveではカメラによる顔の動きのトラッキングや、任意でマイク音声によるリップシンクができます。アバターの書き出しと読み込みにも対応します。

## 目的・背景

- 自分のイラストからアニメーションアバターを作り、編集・調整して配信などで使うためのスタジオです。アバター作成の手順1と4はClaude CodeまたはCodexなどのコーディングエージェントが担当し、手順2と3はエディターで行います。

## 依存関係

- エディターとLiveページにはNode.jsが必要です。レイヤーの再構築にはuvとPython、エージェントがアバターを作成する際の動作レビューにはPlaywright Chromiumを使います。

## 実行条件

- サンプルを試すにはNode.js 22.17以上とGitが必要です。`npx create-mesh-avatar-studio`、`cd mesh-avatar-studio`、`npm run dev`の順に実行します。自分でリポジトリをcloneした場合は`npm install`の後に`npm run doctor`を実行します。Liveページでカメラを使う場合はChromeまたはEdgeで開きます。

対応言語: リポジトリREADMEには英語、日本語、簡体字中国語のREADMEへのリンクがある。音声認識、音声合成、文章生成、翻訳などの機能別対応言語はREADME抜粋から確認できない。（出典: https://github.com/shinshin86/mesh-avatar-studio）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.17以上とGitを用意し、`npx create-mesh-avatar-studio`、`cd mesh-avatar-studio`、`npm run dev`を実行します。ターミナルに表示されたURLを開くと、同梱サンプルを編集できます。自分のイラストから作る場合は、リポジトリ内でエージェントに`docs/agent-guide.md`に従って画像からアバターを作成するよう依頼します。

## 変更履歴

- 2026-12-04: 初回登録
