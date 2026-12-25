---
name: "2D Parallax Scrolling Lab"
genre: "other"
url: "https://github.com/kumi0708/2d-parallax-scrolling-lab"
flags: ["unverified"]
risk_notes: "元投稿は月光・影・法線の処理を説明しているが、添付READMEで確認できる対象は2Dパララックスのデモ。元投稿の処理や測定値をこのリポジトリの機能として扱わない。"
repo: "kumi0708/2d-parallax-scrolling-lab"
stars: 1
forks: 0
open_issues: 0
size_kb: 15813
language: "JavaScript"
created: "2026-12-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:57:04.472136+00:00"
---

# 2D Parallax Scrolling Lab

## 出来ること

- 手続き生成のドット絵を使い、11枚の背景レイヤーとキャラクターによる視差スクロールを操作できる。リピート方式とチャンク再利用方式を切り替え、継ぎ目、レイヤー速度、更新順序を可視化する。

## 目的・背景

- レイヤーごとの移動量を変えて奥行きを表現する。READMEでは距離 z に対して scroll ≈ 1 / z と説明し、周期ノイズと描画端の丸めで背景の継ぎ目を抑える方法を示している。

## 依存関係

- HTML、CSS、JavaScriptのES Modulesを使用。READMEによればビルド不要。画像は起動時にJavaScriptで生成する。

## 実行条件

- ブラウザでGitHub Pagesのデモを開くか、ローカルで実行する構成。OSやブラウザの最低対応バージョンは添付部分では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「ブラウザで遊ぶ」からデモを開く。左右キーまたはA/Dで移動し、Shiftで走る。パネルでパララックスを切り替え、レイヤー表のscroll値やインスペクタの生成・解放表示を比較する。

## 変更履歴

- 2026-12-25: 初回登録
