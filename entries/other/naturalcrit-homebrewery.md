---
name: "The Homebrewery"
genre: "other"
url: "https://github.com/naturalcrit/homebrewery"
repo: "naturalcrit/homebrewery"
license: "MIT"
stars: 1377
language: "JavaScript"
created: "2015-11-14"
updated: "2026-12-28"
forks: 390
open_issues: 157
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 113369
archived: false
flags: ["unverified"]
risk_notes: "ローカル実行にはNode.js v16以上、MongoDB Community、Gitが必要とREADMEに記載。作品に画像や素材を使って販売・収益化する場合は、それらの権利確認が利用者の責任とされている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125431787216347216"]
fetched_at: "2026-12-28T11:31:59.951579+00:00"
---

# The Homebrewery

## 出来ること

- MarkdownでD&D向けコンテンツを作成し、Player’s Handbook風の見た目に整形できる。単体のスタイルシート `phb.standalone.css` もリポジトリに含まれる。

## 目的・背景

- D&DコンテンツをMarkdownで書き、冊子風のレイアウトに整えるためのツール。

## 依存関係

- READMEのローカル実行手順ではNode.js v16以上、MongoDB Community、Gitをインストールし、Node依存関係を `npm install` で導入する。

## 実行条件

- READMEに従ったローカル実行では `NODE_ENV=local` を設定し、`npm install`、`npm start` を実行する。起動後はブラウザーからローカルサーバーを利用でき、READMEはオフライン利用にも言及している。Docker実行とFreeBSD/FreeNAS向け案内は別資料に案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: Node.js v16以上、MongoDB Community、Gitを用意してリポジトリをcloneし、`NODE_ENV=local` を設定して `npm install`、`npm start` を実行する。Player’s Handbook風の単体CSSは `phb.standalone.css`。

## 変更履歴

- 2026-12-28: 初回登録
