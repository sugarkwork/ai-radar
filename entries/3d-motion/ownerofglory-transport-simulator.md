---
name: "Transit Simulator"
genre: "3d-motion"
url: "https://github.com/ownerofglory/transport-simulator"
repo: "ownerofglory/transport-simulator"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-06-19"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 83
commit_cadence: "daily"
commits_90d: 88
size_kb: 3260207
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順を掲載。実機での動作や投稿者が述べるライブ交通データの実用性は独立検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131165816187957593"]
fetched_at: "2026-12-27T22:23:05.544634+00:00"
---

# Transit Simulator

## 出来ること

- READMEによると、ブラウザーで公共交通をシミュレーションするプロトタイプ。11都市のモジュールを収録し、都市ごとに地下鉄・バス・路面電車・鉄道などの交通モードを設定できる。StuttgartにはVVSリアルタイム交通を使うライブモードがある。

## 目的・背景

- READMEでは、Stuttgartのみの試作から複数都市対応のプラットフォームへ構成を拡張したと説明。都市カタログ、都市定義、都市別ルートマニフェストを追加し、共通の描画・シミュレーション・HUD・ミニマップ等を再利用する設計。

## 依存関係

- README記載: TypeScript、Three.js、Leaflet、Go + WebAssembly、Vite。Node.js 20+、npm、Go 1.23+（WebAssembly対応）が要件。

## 実行条件

- ローカル起動は `npm install` の後に `npm run dev`。READMEには、同梱のビルド済みアプリをGoで配信する方法として `go run ./tools/serve` も記載。ビルドは `npm run build`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20+、npm、Go 1.23+（WebAssembly対応）を用意し、リポジトリで `npm install`、続けて `npm run dev` を実行。ターミナルに表示されるViteのURLを開く。

## 変更履歴

- 2026-12-27: 初回登録
