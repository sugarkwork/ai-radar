---
name: "unfake.js"
genre: "other"
url: "https://github.com/jenissimo/unfake.js"
repo: "jenissimo/unfake.js"
license: "MIT"
language: "JavaScript"
created: "2025-07-21"
updated: "2026-09-29"
forks: 70
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 30429
archived: false
stars: 996
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/dextune/status/2119787088631435314"]
fetched_at: "2026-11-25T06:34:46.336772+00:00"
---

# unfake.js

> 出典の確認日時: 2026-11-25 06:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ピクセルアート向けに、拡大画像からのピクセルサイズ検出、縮小、グリッド整列、色数削減、ノイズやジャギーの除去、アルファ処理を行う。PNG/JPGなどのラスター画像をSVGへ変換する機能もある。ブラウザツールでは設定調整、処理前後の比較、パレット編集、PNG/SVGのダウンロードやコピーができる。

## 目的・背景

- READMEでは、AI生成ピクセルアートに起きるピクセルサイズの不整合や色にじみなどのアーティファクトを整える用途を挙げている。ベクター化では、前処理、色数削減、背景処理、トレース設定を組み合わせてSVGを生成する。

## 依存関係

- README記載の主要要素は、Rust製のunfake-core（WebAssemblyおよびネイティブバイナリ）、量子化用のimagequant、SVGトレース用のImageTracer.js、ブラウザUI用のTweakpane。READMEはOpenCVを使わないとしている。

## 実行条件

- ローカルのブラウザツールはESモジュールを使うため、file://ではなくローカルHTTP(S)サーバー経由で開く必要がある。READMEはPython 3.xのhttp.server、Node.jsのhttp-server、VSCode Live Serverを例示。ライブラリはES modulesとして利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、プロジェクトルートから `python -m http.server 8080` を実行し、ブラウザで `browser-tool` を開いて画像を選択する。ライブラリとして使う場合は `./lib/index.js` から読み込み、ピクセル処理には `processImage`、ベクター化には `vectorizeImage` を呼び出す。

## 変更履歴

- 2026-12-05: 初回登録
