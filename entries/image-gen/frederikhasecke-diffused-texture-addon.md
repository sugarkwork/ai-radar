---
name: "DiffusedTexture"
genre: "image-gen"
url: "https://github.com/FrederikHasecke/diffused-texture-addon"
repo: "FrederikHasecke/diffused-texture-addon"
license: "GPL-3.0"
stars: 265
forks: 13
open_issues: 1
size_kb: 75358
language: "Python"
created: "2024-11-26"
updated: "2026-12-16"
archived: false
commits_30d: 4
commits_90d: 38
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135163415576355134"]
fetched_at: "2026-12-22T01:10:14.618161+00:00"
---

# DiffusedTexture

## 出来ること

- Blender上でStable Diffusion 1.5またはSDXLを使い、3Dメッシュの形状に沿ったテクスチャを生成し、複数視点の結果をUVマップへ投影・ベイクするアドオンです。テキストからの生成と既存テクスチャの編集に対応するとREADMEは説明しています。

## 目的・背景

- READMEによると、深度・エッジ・法線のガイダンスで生成結果をメッシュ形状に合わせ、複数視点の生成結果をUVテクスチャにまとめます。ParallelモードではSDXLが複数視点を1枚の画像グリッドとして処理し、視点間の一貫性を保つ設計です。これはREADMEに記載された機能説明であり、独立した実測結果ではありません。

## 依存関係

- READMEの説明では、Blender内でStable Diffusion 1.5またはSDXLと対応するControlNetを使います。SD 1.5はDepth、Canny、NormalのControlNet、SDXLはControlNet Unionに対応するとしています。個別のPythonパッケージ一覧はここで確認できたREADME本文の範囲に記載がありません。

## 実行条件

- READMEのバッジはBlender 4.2以上、5.2 LTSまでを示しています。READMEは処理がローカルGPU上で動作すると説明しています。必要なGPU機種・VRAMなどの詳細条件は、確認できた本文の範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された流れは、Blenderでメッシュを選び、テクスチャのプロンプトを入力するか既存テクスチャを指定し、生成を実行することです。生成では4・9・16視点を使い、各視点の結果をメッシュのUVへ投影して統合します。設定や処理時間はモデル、モード、入力により異なります。

## 変更履歴

- 2026-12-22: 初回登録
