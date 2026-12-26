---
name: "201 · Dubai Drive"
genre: "other"
url: "https://github.com/mike201ai/gta-dubai"
repo: "mike201ai/gta-dubai"
license: "unknown"
stars: 2
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 28796
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある制作時間、人数・車両数、個別の実装技巧、10.8 MBの単一HTML出力については、添付READMEでは確認できない。READMEでは単一ファイル出力を説明しているが、サイズは記載されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136492631425524184"]
fetched_at: "2026-12-26T02:09:42.250060+00:00"
---

# 201 · Dubai Drive

## 出来ること

- Three.js製のブラウザー向け3Dゲーム。READMEによると、ドバイ中心部を車で走行し、6か所で活動を行える。車、プレイヤー、交通、歩行者などの3D要素を含む。

## 目的・背景

- READMEは、ゲームをブラウザーで実行するプロジェクトとして紹介している。街の道路・水域・建物・地点を `src/layout.js` にまとめ、都市やランドマーク、走行、交通、描画などを複数のソースファイルに分けている。

## 依存関係

- README記載の実行条件はNode.js 22.12以降とWebGL 2対応ブラウザー。依存パッケージの個別一覧は添付READMEに記載されていない。

## 実行条件

- 開発版は `npm ci` の後に `npm run dev` で起動する。`npm run build` は `dist/index.html` という単一ファイルを生成し、サーバーなしで実行できるとREADMEに記載。ゲーム内テキストはオランダ語。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.12以降とWebGL 2対応ブラウザーを用意する。 2. `npm ci` を実行する。 3. 開発版は `npm run dev`、単一HTMLを生成する場合は `npm run build` を実行する。Blenderモデルを編集する場合は `art/car.py` または `art/burj.py` を使う。READMEは、これらのスクリプトが `art/` 内の `.blend` と `src/` 内の `.glb` を上書きすると説明している。

## 変更履歴

- 2026-12-26: 初回登録
