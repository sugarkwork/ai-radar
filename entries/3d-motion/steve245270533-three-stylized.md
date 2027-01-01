---
name: "three-stylized"
genre: "3d-motion"
url: "https://github.com/Steve245270533/three-stylized"
repo: "Steve245270533/three-stylized"
flags: ["unverified"]
risk_notes: "READMEの記載内容に基づく登録。実行や描画結果の独立検証は行っていない。"
stars: 82
forks: 4
open_issues: 0
size_kb: 445
language: "TypeScript"
created: "2026-07-27"
updated: "2026-08-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138241439125717086"]
fetched_at: "2027-01-01T03:02:25.933764+00:00"
---

# three-stylized

## 出来ること

- Three.jsの草原レンダラー。プロシージャル地形、草のインスタンス配置、風によるアニメーション、色・明るさ・指向性ライトの更新、任意の野花生成に対応するとREADMEに記載。

## 目的・背景

- 草原のスタイライズド表現をThree.jsで利用するためのプロジェクト。READMEではcortiz2894/stylized-componentsに着想を得て改変したと説明している。

## 依存関係

- READMEによると、Three.js以外に追加のフレームワークまたはレンダリング依存関係は不要。デモ実行にはpnpm 11または互換パッケージマネージャーを使用する。

## 実行条件

- Node.js ^20.19.0 または >=22.12.0、pnpm 11または互換パッケージマネージャー、WebGL対応ブラウザー。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のThree.js rendererとcameraを用意し、`import { Grass } from './src/grass'`で読み込む。`new Grass({...})`で設定し、`scene.add(meadow)`で追加する。アニメーションループ内で`meadow.update(time * 0.001)`を呼んでから描画する。不要になったらsceneから取り除き、`meadow.dispose()`を呼ぶ。デモは`pnpm install`後に`pnpm dev`で起動する。

## 変更履歴

- 2027-01-01: 初回登録
