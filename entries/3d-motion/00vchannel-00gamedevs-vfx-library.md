---
name: "00gamedevs vfx"
genre: "3d-motion"
url: "https://github.com/00vchannel/00GameDevs-VFX-Library"
repo: "00vchannel/00GameDevs-VFX-Library"
license: "MIT"
stars: 219
language: "JavaScript"
created: "2026-11-03"
updated: "2026-12-26"
forks: 23
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 16
size_kb: 40587
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/BeyondTheBoxCN/status/2136967797725134909"]
fetched_at: "2026-12-27T07:54:47.929340+00:00"
---

# 00gamedevs vfx

## 出来ること

- Three.js用のプロシージャル3Dビジュアルエフェクトを107種収録。メッシュ、リボン、データテクスチャ、GLSLシェーダーを実行時に生成し、色やサイズ、速度、細部、密度、数量、広がりをパラメータで調整できるとREADMEは説明している。個々のエフェクトをシーンに追加し、更新・終了時に破棄するコード例も掲載。

## 目的・背景

- READMEによると、エフェクトは小さなコードとして用意され、外部画像テクスチャやGLBモデルを使わず、実行時依存なしでThree.jsのゲームに組み込める。GPU負荷の目安はカタログに記載されるが、実際のフレーム時間は画面占有率、同時使用数、ハードウェアに依存するとの注意がある。

## 依存関係

- READMEはランタイム依存なしと説明。利用例ではThree.jsを読み込み、エフェクトをシーンと既存のアニメーションループに接続する。React Three Fiberの利用例もある。

## 実行条件

- README記載の導入例は `npm i github:00vchannel/00GameDevs-VFX-Library`。個別ファイルの追加には `npx github:00vchannel/00GameDevs-VFX-Library add fireball --dir ./src/vfx` を案内。複製後のプレビューは `npm run preview` で起動するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Three.jsを読み込み、`00gamedevs-vfx/effects/black-hole` からエフェクトをimportする。`createBlackHole({ size: 1.2, speed: 1.0 })` で生成して `scene.add(fx.group)`、既存ループから `fx.update(deltaSeconds)` を呼び、終了後に `scene.remove(fx.group)` と `fx.dispose()` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
