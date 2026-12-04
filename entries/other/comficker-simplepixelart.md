---
name: "Simple Pixel Art"
genre: "other"
url: "https://github.com/comficker/simplepixelart"
repo: "comficker/simplepixelart"
stars: 24
forks: 2
open_issues: 0
size_kb: 4594
language: "Vue"
created: "2026-02-07"
updated: "2026-11-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120109217587863707"]
fetched_at: "2026-11-28T11:29:37.651307+00:00"
---

# Simple Pixel Art

## 出来ること

- READMEによると、ブラシ・塗りつぶし・レイヤー・無制限の取り消し/やり直しを備えたピクセルエディターです。フレーム単位のアニメーションとGIF/スプライトシート出力、タイルセットやタイルマップ編集、画像からのピクセルアート変換に対応し、PNG・SVG・JSON・GIF・スプライトシートを書き出せます。

## 目的・背景

- ピクセルアートの作成、アニメーション、タイル素材の編集・出力をブラウザー上で行うフロントエンドです。READMEではゲスト利用が可能で、編集内容はローカルに自動保存されると説明されています。

## 依存関係

- ローカルでの起動にはBunとNode 22が必要とREADMEに記載されています。Nuxt 4（Vue 3）とPiniaを使用します。ギャラリー、パレット、クラウド保存、認証には、READMEによればオープンソースではないホスト型REST APIを利用します。

## 実行条件

- README記載のローカル起動手順は `bun install` の後に `bun dev` です。環境変数でバックエンドAPIのベースURL、サイトURL、広告・分析スクリプトの有効状態を設定できます。エディターの描画・アニメーション・タイルセット・変換・書き出しはブラウザー内で動作するとREADMEに説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、アカウント登録なしでブラウザー上のエディターを使い始められると案内しています。ローカルで試す場合は、BunとNode 22を用意し、`bun install`、続けて `bun dev` を実行します。

## 変更履歴

- 2026-12-04: 初回登録
