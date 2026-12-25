---
name: "Blueprint3D"
genre: "3d-motion"
url: "https://github.com/furnishup/blueprint3d"
flags: ["unverified"]
risk_notes: "READMEではプロトタイプ段階での設計上の課題やテストスイートの整備予定が挙げられている。対応OSとNode.jsの対応バージョンは不明。"
repo: "furnishup/blueprint3d"
stars: 2012
forks: 585
open_issues: 102
size_kb: 9013
language: "TypeScript"
created: "2015-07-09"
updated: "2021-01-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:06:30.970642+00:00"
---

# Blueprint3D

## 出来ること

- 2Dの間取りを作成し、室内のアイテムを配置して3Dで設計できる。サンプルアプリにはモデルやテクスチャも含まれる。

## 目的・背景

- three.jsを利用した、住宅やアパートなどの室内設計向けカスタマイズ可能なアプリケーション。

## 依存関係

- READMEはthree.js、jQueryへの依存を説明している。ローカルビルドにはnpm 3以上とGruntを要求する。

## 実行条件

- exampleディレクトリをローカルHTTPサーバーで配信する。READMEはPython 2とPython 3の標準HTTPサーバーを例示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、npm 3以上とGruntを用意する。ルートで npm install、grunt の順に実行する。cd example で移動し、Python 3なら python -m http.server を実行してブラウザーで開く。

## 変更履歴

- 2026-12-25: 初回登録
