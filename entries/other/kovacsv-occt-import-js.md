---
name: "occt-import-js"
genre: "other"
url: "https://github.com/kovacsv/occt-import-js"
repo: "kovacsv/occt-import-js"
license: "LGPL-2.1"
stars: 303
language: "C++"
created: "2022-01-23"
updated: "2024-12-03"
forks: 71
open_issues: 31
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 79497
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138442010910474241"]
fetched_at: "2027-01-01T02:42:34.119541+00:00"
---

# occt-import-js

## 出来ること

- BREP・STEP・IGESファイルを読み込み、階層情報やメッシュを含むJSON形式の結果を返す。メッシュ形状はthree.jsと互換性があるとREADMEに記載されている。ブラウザー内およびNode.jsモジュールとして利用できる。

## 目的・背景

- OpenCascadeのインポート機能をEmscripten経由で利用し、CADファイルをWebアプリケーションなどから読み込むためのライブラリ。READMEにはOnline 3D Viewerでの利用例とコード例へのリンクがある。

## 依存関係

- 実行時に `occt-import-js.js` と `occt-import-js.wasm` が必要。Node.js利用では `occt-import-js` モジュールを読み込む。

## 実行条件

- ブラウザーまたはNode.jsで利用する。READMEのWindowsビルド手順ではCMake 3.6以上とEmscripten SDKが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `occt-import-js` を導入し、初期化後にファイル内容を `Uint8Array` として用意して `ReadBrepFile`、`ReadStepFile`、`ReadIgesFile` のいずれかへ渡す。三角形分割設定には単位、線形偏差の種類・値、角度偏差を指定できる。

## 変更履歴

- 2027-01-01: 初回登録
