---
name: "KityMinder Editor"
genre: "other"
url: "https://github.com/fex-team/kityminder-editor"
repo: "fex-team/kityminder-editor"
license: "GPL-2.0"
stars: 3175
language: "JavaScript"
created: "2014-12-19"
updated: "2023-09-12"
forks: 907
open_issues: 654
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1841
archived: false
flags: ["unverified"]
risk_notes: "投稿内のMuse連携手順は投稿者の提案で、リポジトリのREADMEによる実装確認はない。短縮URLの配布先は未解決。README記載の依存・実行条件は開発用手順であり、現行環境での実用性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/0xGky/status/2138882915559678293"]
fetched_at: "2027-01-01T08:11:17.888912+00:00"
---

# KityMinder Editor

## 出来ること

- READMEによると、テキスト編集、ノードの折りたたみ・挿入・削除・並べ替え・整理、スタイルやアイコンの設定、取り消し・やり直し、Markdown形式のメモ、画像・リンク挿入、レイアウト・テーマ切替、縮小ナビゲーションに対応する。JSON・text・Markdownは読み書きでき、SVG・PNGは書き出しのみ。第三者形式の対応はkityminder-protocolで拡張できると説明されている。

## 目的・背景

- READMEは、木・図・ネットワーク状のデータを編集するためのツールと説明する。百度FEXがkityminder-coreを基盤に開発し、百度脑图で使用されていると記載。投稿者は、散在するアイデアをMuseに渡してグループ分けと親子関係を整理し、確認後にマインドマップ化する使い方を提案している。

## 依存関係

- READMEではAngularJSに依存すると説明。開発手順ではNode.js、npm、npm run init、Gruntを使用する。

## 実行条件

- READMEの開発手順は、リポジトリのルートでnpm run init後にgrunt devを実行するもの。ビルド後はdist内のindex.htmlを開いて実行できると記載されている。現行環境での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者の提案: アイデアを原文のままMuseに渡し、中心テーマを伝えて、先にグループ分けと下位アイデアを示すよう依頼する。分類と階層を自分で確認してからマインドマップにする。READMEにはMuseとの連携手順は記載されていない。

## 変更履歴

- 2027-01-01: 初回登録
