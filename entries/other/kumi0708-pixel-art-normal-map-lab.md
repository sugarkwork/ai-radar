---
name: "Pixel Art Normal Map Lab"
genre: "other"
url: "https://github.com/kumi0708/pixel-art-normal-map-lab"
flags: ["unverified"]
risk_notes: "元投稿が説明する建築空間の光線積分・深度遮蔽処理は、添付READMEでは確認できない。登録対象はREADMEに記載されたリポジトリの機能。"
repo: "kumi0708/pixel-art-normal-map-lab"
stars: 3
forks: 0
open_issues: 0
size_kb: 3647
language: "JavaScript"
created: "2026-11-24"
updated: "2026-11-30"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:56:57.629973+00:00"
---

# Pixel Art Normal Map Lab

## 出来ること

- スプライトの法線マップ生成、ポイントライトによる陰影確認、生成途中の距離・高さ・法線の可視化ができる。床タイルのシームレスな法線生成とアニメーションのフレーム別処理も解説されている。

## 目的・背景

- 輪郭から高さ場を構成し、その勾配から法線を求める実装例。READMEではSpriteCookの記事で解説された手法をJavaScriptで実装したと説明している。明度ディテールを有効にすると元絵の輝度も高さに反映される。

## 依存関係

- READMEによるとアプリは依存ライブラリなしのJavaScript実装。法線生成は js/normalmap.js、照明計算は js/lighting.js に配置されている。

## 実行条件

- ブラウザ用ラボ。入力はアルファ0または255のハードエッジRGBAスプライトを前提とする。スプライトシートはフレームごとに処理する。対応OSの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモ https://kumi0708.github.io/pixel-art-normal-map-lab/ を開く。スプライトをクリックして生成工程を表示し、マウス移動でライトを動かす。表示を法線マップに切り替え、bevel・top・detail・ぼかしの違いを確認する。

## 変更履歴

- 2026-12-25: 初回登録
