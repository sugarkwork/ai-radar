---
name: "Film River"
genre: "3d-motion"
url: "https://github.com/jackspiluttini/film-river"
repo: "jackspiluttini/film-river"
license: "MIT"
stars: 12
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 22688
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・動作例は作者による報告で、独立検証されていない。作者自身がラフな部分が残ると記載している。MITライセンスはスクリプトとスキルが対象で、映像作品は対象外。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/nagi_aiwatch/status/2138242369170591744"]
fetched_at: "2026-12-30T16:55:14.606922+00:00"
---

# Film River

## 出来ること

- Claude Codeで使うスキルとスクリプトを提供し、地面上を流れる川、泡、飛沫、動く物体の周囲の細かい水をシミュレーションして、Blenderで水面などをレンダリングする。README記載の用途は、地面上を流れる水と水中の移動物体。外洋、コップの水、高い滝向けではない。

## 目的・背景

- 映画の川のショットで使った手法を、別のシーンで似た川を作るための開始点として公開。映画の正確なショット、動物の素材、スキャンデータ、シーンは含まれない。

## 依存関係

- READMEではNVIDIA Warpを使用すると説明。必要環境としてNVIDIA製GPU、Blender 4.2以上、Python 3.10以上を挙げている。NVIDIA WarpとBlenderにはそれぞれ独自のライセンスがある。

## 実行条件

- READMEの動作確認環境はWindows、RTX 4060 Laptop、Blender 5.0、Warp 1.20。必要なGPUメモリとディスク容量は粒子数や設定に依存する。READMEの例ではcell=.035の例の実行中に12 GBのディスク容量が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをZIPでダウンロードして展開し、そのフォルダをClaude Codeで開く。例として「Run the example on my graphics card」などを指示する。READMEによるとClaudeがスキルを自動検出し、インストール前に確認する。

## 変更履歴

- 2026-12-30: 初回登録
