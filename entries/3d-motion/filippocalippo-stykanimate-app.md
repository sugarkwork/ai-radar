---
name: "StykAnimate"
genre: "3d-motion"
url: "https://github.com/filippocalippo/StykAnimate-App"
flags: ["unverified"]
risk_notes: "機能はREADMEの記述に基づく。macOSのビルドターゲットは未テスト。"
repo: "filippocalippo/StykAnimate-App"
stars: 1679
forks: 264
open_issues: 33
size_kb: 63618
language: "JavaScript"
created: "2026-09-09"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 33
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2133721153546097117"]
fetched_at: "2026-12-25T01:32:42.587576+00:00"
---

# StykAnimate

## 出来ること

- 棒人間のポーズ編集、腕・脚のIK、奥行きのある3Dフィギュア、独自フィギュア作成に対応すると説明されている。レイヤー付きタイムライン、補間、オニオンスキン、カメラ移動、粒子エフェクトを備える。MP4、透過WebM、GIF、APNG、画像連番、編集可能な.piv/.stkへの書き出しを案内している。

## 目的・背景

- PivotやStick Nodesのプロジェクトを開き、ローカルで編集・描画するためのアプリ。Windows、Linux、ブラウザー向け。任意の学校用ワークスペースに保存したコピーは講師が閲覧できる。デスクトップ版の匿名統計送信は設定から無効化できるとREADMEに記載されている。

## 依存関係

- ソースビルドにはNode.js 22以上、Rust、wasm-bindgen-cli 0.2.129、clangが必要。Python 3.11以上は開発・パッケージング用で、アプリの実行には不要。

## 実行条件

- Windows/Linuxはリリースページ、ブラウザー版は https://app.stykanimate.com から利用できる。ブラウザー版は読み込み後にオフラインで動作するとされる。macOSは未テストのビルドターゲット。コードはGPL-3.0-or-laterで、同梱の第三者コンポーネントには個別のライセンスがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーで https://app.stykanimate.com を開く。デスクトップ版はREADMEのDownloadリンクから対応するリリースを選ぶ。ソースから起動する場合は、依存ツールを準備してリポジトリ内で `npm ci`、`npm run engine:build`、`npm start` を順に実行する。ブラウザーでソース版を起動する場合は最後に `npm run serve` を使う。

## 変更履歴

- 2026-12-25: 初回登録
