---
name: "Stained Glass Game VFX"
genre: "3d-motion"
url: "https://github.com/iamtechartist/stained-glass-game-vfx"
flags: ["unverified"]
risk_notes: "ホール生成スクリプトの実行に必要なBlenderのバージョンや条件はREADMEに記載されていない。"
repo: "iamtechartist/stained-glass-game-vfx"
stars: 11
forks: 8
open_issues: 1
size_kb: 6449
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131622579458736239"]
fetched_at: "2026-12-27T11:52:42.462580+00:00"
---

# Stained Glass Game VFX

## 出来ること

- READMEによると、ブラウザー上で動く15秒ループの魔法戦闘VFXを、停止・シーク・4分の1速度で再生できる。シェーダー、リグ付きキャラクター2体とアニメーションクリップ、ゴシック様式のホール、JavaScriptで合成したサウンドをリポジトリに収録。ホールは `blender/make_hall_kit.py` から `public/models/hall.glb` を生成すると説明されている。

## 目的・背景

- READMEでは、作品を構成する効果や素材をリポジトリ内で調べて再利用できるとしている。掲載されている内容は作者による説明で、ここでは独立した実行・品質検証はしていない。

## 依存関係

- README記載の実行環境はNode.js 20.19以上、three.js 0.187、Vite。追加依存はないとREADMEに記載。WebGPUで動作し、非対応環境ではWebGL 2へフォールバックする。ホール生成スクリプトを実行するためのBlenderのバージョンや追加条件は記載されていない。

## 実行条件

- READMEの手順は `npm install`、続いて `npm run dev`。静的ファイルのビルドには `npm run build` を使う。ブラウザーのライブ版はREADMEに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Node.js 20.19以上の環境で `npm install`、`npm run dev` を実行する。README記載では、ブラウザー版はインストール不要で、リンクを開いてEnterを押すと再生する。

## 変更履歴

- 2026-12-27: 初回登録
