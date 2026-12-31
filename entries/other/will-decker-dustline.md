---
name: "DUSTLINE"
genre: "other"
url: "https://github.com/will-decker/dustline"
repo: "will-decker/dustline"
license: "MIT"
stars: 16
language: "TypeScript"
created: "2026-12-18"
updated: "2026-12-20"
forks: 4
open_issues: 1
commits_30d: 53
commit_cadence: "daily"
commits_90d: 53
size_kb: 26313
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる course.ts の GRAVITY 変更（1.62から9.81）と滞空時間の変化は、添付READMEでは確認できていない。投稿記載のゲームプレイ効果は独立検証されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:13:40.037344+00:00"
---

# DUSTLINE

## 出来ること

- Three.jsとRapier 3D physics WASMを含む月面車ゲーム。Chase、Quick run、AI Duelのソロモードをブラウザーまたは単体HTMLでプレイできる。READMEは、地面を離れると照準は安定する一方で操舵できなくなると説明している。

## 目的・背景

- 月面電波望遠鏡の遺跡を舞台に、最後の電力セルを運ぶゲームとして紹介されている。作者は個人制作の実験作と記載。

## 依存関係

- ソースからビルドする場合はNode.js 22以上とnpmが必要。単体HTMLにはThree.js、Rapier 3D physics WASM、Blender GLBモデル、地形データ、音声、フォント、ライセンス情報が含まれる。

## 実行条件

- WebGL 2とハードウェアアクセラレーションを備えたデスクトップブラウザーを推奨。単体HTMLは保存して file:// から起動でき、ソロモードはオフライン動作。オンラインのプライベート対戦には任意のNode WebSocketサーバーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Node.js 22以上の環境で npm ci、npm run release を実行する。生成したDUSTLINE.htmlを保存して開くとソロモードをプレイできる。

## 変更履歴

- 2026-12-31: 初回登録
