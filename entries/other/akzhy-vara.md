---
name: "Vara"
genre: "other"
url: "https://github.com/akzhy/Vara"
repo: "akzhy/Vara"
license: "MIT"
stars: 293
language: "JavaScript"
created: "2019-01-10"
updated: "2024-08-03"
forks: 47
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2269
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135466152302350690"]
fetched_at: "2026-12-22T22:51:10.143855+00:00"
---

# Vara

## 出来ること

- READMEによると、VaraはSVGを使って文字を描画するアニメーションを作成するJavaScriptライブラリ。テキストブロックごとに文字列やフォントサイズ、色、線幅、表示時間、位置、文字間隔、自動再生、キューなどを設定できる。READMEにはフォント読み込み後に処理するready、手動再生のdraw、全ブロックを再生するplayAllなどのメソッドも記載されている。

## 目的・背景

- 手書き風の文字描画アニメーションをウェブページに組み込む用途のライブラリ。READMEには、文字情報を含むJSON形式の専用フォントを利用するとある。

## 依存関係

- READMEは追加の依存関係を示していない。

## 実行条件

- README記載の基本例では、コンテナ要素のセレクター、専用フォントJSONのURL、描画するテキストブロック配列、オプションを渡してVaraを初期化する。NPMでの導入方法と、minifiedファイルをscript要素で読み込む方法が記載されている。READMEは1.xがSVGを使い、v2はcanvasを使うため破壊的変更の可能性があると述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install vara --save`で導入するか、README記載のscript要素でライブラリを読み込む。2. コンテナ要素とフォントJSONのURLを用意する。3. `new Vara("#element", "font.json", [{ text: "Handwritten" }], { fontSize: 46 });`のように初期化する。フォントJSONには文字描画に必要な情報が含まれるとREADMEに説明されている。

## 変更履歴

- 2026-12-22: 初回登録
