---
name: "Open Scenes"
genre: "3d-motion"
url: "https://github.com/egeozin/open-scenes"
repo: "egeozin/open-scenes"
license: "MIT"
stars: 285
language: "Python"
created: "2026-12-07"
updated: "2026-12-09"
forks: 38
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 3986
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:35:38.480172+00:00"
---

# Open Scenes

## 出来ること

- READMEによると、1枚の画像からブラウザーで操作できる3Dシーンを構築し、追加した3Dオブジェクトや照明、天候などを動かせる。工程として、MoGe-2による深度とカメラ内部パラメーターの推定、Blenderでの3Dプロキシ作成、WebGPUでの描画・シミュレーションを説明している。

## 目的・背景

- READMEは、元画像の静的部分の画素を保ちながら、同じカメラに合わせたメートル単位の3D空間を構築する方針を説明している。

## 依存関係

- README記載の構築工程ではMoGe-2、SegFormer-B5、ViTMatte-Base、Blenderを使用。ブラウザー側はWebGPUを利用し、WebGL2フォールバックもあると記載。

## 実行条件

- READMEはChrome、Edge、Safari 18以降で動作すると記載し、WebGL2フォールバックとスマートフォンでのタッチ操作にも言及している。デモはインストールやサインイン不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の工程概要：1. 画像からMoGe-2でメートル単位の深度とカメラ内部パラメーターを推定する。2. 地面・縁石・建物壁を合わせ、SegFormer-B5とViTMatte-Baseで空のマットを抽出し、Blenderで対応する3Dプロキシを作成する。3. 元画像の照明を線形HDRレイヤーに分け、法線・ラフネス・深度マップをベイクする。4. WebGPUで3Dシミュレーションを実行する。READMEには手順の概要はあるが、ここに記載した説明だけでは再現に必要な全設定やコマンドは揃わない。

## 変更履歴

- 2026-12-27: 初回登録
