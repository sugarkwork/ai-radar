---
name: "MathBox"
genre: "3d-motion"
url: "https://github.com/unconed/mathbox"
repo: "unconed/mathbox"
license: "MIT"
stars: 1518
language: "JavaScript"
created: "2015-09-28"
updated: "2023-05-05"
forks: 126
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16989
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録。実行環境での動作は独立検証していない。リポジトリの最終更新は2023-05-05で、直近30日・90日のコミットは0件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2137546506076905903"]
fetched_at: "2026-12-28T21:42:13.056751+00:00"
---

# MathBox

## 出来ること

- ブラウザー上でWebGLを使い、プレゼンテーション品質の数式図を描画する。Three.jsとShaderGraphを基盤とし、数式関係の可視化や宣言的なアニメーションに使える。READMEには音声ビジュアライザー、形状マッピング、ラベル表示、頂点変形などのデモが案内されている。

## 目的・背景

- 数式の関係をブラウザー上で図示し、アニメーションや操作を加えた可視化を構築するためのライブラリ。

## 依存関係

- READMEのnpm手順では `mathbox` と `three` をインストールする。使用例ではThree.jsの `OrbitControls` とMathBoxのCSSも読み込む。CDN例ではThree.js 0.137.0と同じ版のOrbitControlsを指定している。

## 実行条件

- ブラウザー上でWebGLを利用するJavaScriptプロジェクト向け。npmとWebpackなどのバンドラー、またはCDNを使った読み込み方法がREADMEに記載されている。READMEに具体的なブラウザー対応表や最低バージョンの記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm利用時は `npm install mathbox three` を実行し、`mathbox/mathbox.css`、Three.js、`OrbitControls`、MathBoxを読み込む。`MathBox.mathBox({ controls: { klass: THREE.OrbitControls } })` で初期化し、返されたAPIに `.cartesian({ range: [[-2, 2], [-1, 1], [-1, 1]], scale: [2, 1, 1] }).axis({ axis: 1 }).axis({ axis: 2 })` を連結して座標系と軸を追加する。

## 変更履歴

- 2026-12-28: 初回登録
