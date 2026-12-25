---
name: "Pixel Art Rotation Lab"
genre: "other"
url: "https://github.com/kumi0708/pixel-art-rotation-lab"
repo: "kumi0708/pixel-art-rotation-lab"
stars: 1
forks: 0
open_issues: 0
size_kb: 2000
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133411867993473311"]
fetched_at: "2026-12-25T07:11:39.699462+00:00"
---

# Pixel Art Rotation Lab

## 出来ること

- ナイーブ回転、RotSprite、ベイク角度、スプライトスタッキングをブラウザで比較できる。角度、方向数、色の許容差、スライス間隔、輪郭線の付け方を調整できる。

## 目的・背景

- ドット絵の回転時に生じる輪郭の欠け、ちらつき、補間による新色を解説する。RotSpriteでは透明画素の正規化、Scale2xの3回適用、逆写像による回転、中心点の採用という手順を示す。ベイク角度とスライスを重ねる立体表現の実装も掲載する。

## 依存関係

- READMEによると、ブラウザ版は依存ゼロの素のJavaScriptで実装されている。回転処理はsrc/core/rotate.js、積層描画はsrc/core/stack.js、角度計算はsrc/core/angle.jsに対応する。

## 実行条件

- GitHub Pagesのブラウザデモが案内されている。READMEには日本語・英語の切り替えとWASD・矢印キー操作の記載がある。内部解像度320×180で描画して4倍に拡大する構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「ブラウザで遊ぶ」からデモを開く。角度スライダーまたは自動回転で方式を比較する。「RotSpriteの内部」で色の許容差を調整し、スプライトスタッキングではスライス間隔や回転方式を変更する。

## 変更履歴

- 2026-12-25: 初回登録
