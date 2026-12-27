---
name: "Moth and Lantern Game VFX (three.js)"
genre: "3d-motion"
url: "https://github.com/iamtechartist/moth-lantern-game-vfx"
repo: "iamtechartist/moth-lantern-game-vfx"
license: "MIT"
stars: 5
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4915
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2131195240073867341"]
fetched_at: "2026-12-27T22:09:08.848308+00:00"
---

# Moth and Lantern Game VFX (three.js)

## 出来ること

- READMEによると、夜の森とランタンを舞台にしたブラウザ上の3Dデモを実行できる。蛾の群れを使ったSwarm cloak、Lantern flare、Wing dust、Chain ignite、Eclipseの5演出を収録。Keeperのリグ付きモデル、コード生成の音、WebGPUおよびWebGL 2の描画経路が説明されている。READMEに記載された機能の独立した実機検証はしていない。

## 目的・背景

- 蛾の群れ、ランタン、Keeperを組み合わせたリアルタイムのゲーム向けVFX表現を示すデモ。READMEでは各演出をタイムラインとして構成し、CPUで群れを誘導しながらインスタンスメッシュで描画する仕組みなどを紹介している。

## 依存関係

- README記載ではthree.js 0.187、Viteを使用し、それ以外の依存関係はない。

## 実行条件

- Node.js 20.19以降が必要。README記載の手順は `npm install` の後に `npm run dev` または `npm run build`。ブラウザではWebGPUを使用し、WebGL 2へのフォールバックも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのライブデモをブラウザで開き、Enterを押す。ローカル実行はリポジトリで `npm install`、続けて `npm run dev`。演出は画面のボタンまたは1〜5キーで選択できる。

## 変更履歴

- 2026-12-27: 初回登録
