---
name: "SiriWave"
genre: "other"
url: "https://github.com/kopiro/siriwave"
repo: "kopiro/siriwave"
license: "MIT"
stars: 1735
language: "JavaScript"
created: "2014-05-16"
updated: "2024-06-18"
forks: 174
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8107
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2138949970967613666"]
fetched_at: "2027-01-01T23:17:06.841660+00:00"
---

# SiriWave

## 出来ること

- Canvas APIを使って、Siri風の波形アニメーションをブラウザー上に描画するJavaScriptライブラリ。iOS風とiOS 9風のスタイル、速度・振幅などの設定、曲線定義の上書き、アニメーションの開始・停止・破棄に対応するとREADMEに記載されています。

## 目的・背景

- READMEでは、Siriの波形をJavaScriptとCanvas APIで再現するプロジェクトと説明されています。マイク入力との連携については、READMEが外部デモを案内していますが、このリポジトリ自体の対応手順は示されていません。

## 依存関係

- ブラウザーではUMDパッケージをunpkg CDNから読み込めます。ESモジュールとして使う場合は、READMEに `npm install siriwave` または `npm add siriwave` と記載されています。開発用ビルドにはRollupJSを使うと記載されています。

## 実行条件

- READMEに記載された利用方法はブラウザー上でのCanvas描画です。対応ブラウザーの範囲や最低バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ブラウザー利用では `<script src="https://unpkg.com/siriwave/dist/siriwave.umd.min.js"></script>` を読み込みます。ESモジュール利用では先に `npm install siriwave` または `npm add siriwave` を実行し、`import SiriWave from "siriwave";` とします。2. `<div id="siri-container"></div>` を用意します。3. `new SiriWave({ container: document.getElementById("siri-container"), width: 640, height: 200 })` で初期化します。速度・振幅・スタイルなどはコンストラクターのオプションで設定できます。

## 変更履歴

- 2027-01-02: 初回登録
