---
name: "nipplejs"
genre: "other"
url: "https://github.com/yoannmoinet/nipplejs"
repo: "yoannmoinet/nipplejs"
license: "MIT"
stars: 1960
language: "TypeScript"
created: "2015-09-05"
updated: "2026-05-26"
forks: 199
open_issues: 30
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 188092
archived: false
flags: ["unverified"]
risk_notes: "投稿はモバイル操作用と紹介している。READMEはタッチ対応インターフェース向けと説明するが、対応端末・ブラウザーの一覧や実機での動作確認結果は確認できない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AKhomssi/status/2138139014435922284"]
fetched_at: "2026-12-30T16:42:21.839514+00:00"
---

# nipplejs

## 出来ること

- タッチ対応インターフェース向けの仮想ジョイスティックを作成し、方向イベントやデータを扱える。READMEにはdynamic・semi・staticの各モード、マルチタッチ設定、DOM描画を行わないdataOnly設定、サイズや閾値などのオプションが記載されている。

## 目的・背景

- 投稿者は、ブラウザーゲームをノートPC上だけに留めず共有しやすくするためのツールとして、nipplejsをモバイル操作用の仮想ジョイスティックとして紹介している。これは投稿者による説明であり、独立した効果検証ではない。

## 依存関係

- READMEはnpmでのインストール方法を示している。実行時の追加依存関係について、提供されたREADME本文からは確認できない。

## 実行条件

- READMEによると、ジョイスティックのコンテナにはrelative・absolute・fixedのいずれかのCSS positionが必要。staticの場合は正しく配置されず、ライブラリがコンソールに警告すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install nipplejs --save`で導入する。READMEの例に従い、CommonJSなら`require('nipplejs').create(options)`、ES moduleなら`import nipplejs from 'nipplejs'`の後に`nipplejs.create(options)`を呼び出す。利用するコンテナ要素には`position: relative`、`absolute`、または`fixed`を設定する。

## 変更履歴

- 2026-12-30: 初回登録
