---
name: "p5.mapper"
genre: "other"
url: "https://github.com/jdeboi/p5.mapper"
repo: "jdeboi/p5.mapper"
license: "MIT"
stars: 126
language: "TypeScript"
created: "2021-11-06"
updated: "2026-10-04"
forks: 12
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 10172
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130678606779105452"]
fetched_at: "2026-12-28T09:56:53.339241+00:00"
---

# p5.mapper

## 出来ること

- p5.js のインタラクティブなアルゴリズムスケッチを、四角形、三角形、ベジェ形状、LEDラインに合わせてキーストーン補正し投影するライブラリです。READMEには基本、ライン、ベジェ、動画、instance modeの例とAPIリファレンスが案内されています。

## 目的・背景

- p5.jsで作成したスケッチを複数の投影面へ合わせるためのプロジェクションマッピングライブラリです。READMEによると、処理の一部はProcessing Keystone Libraryとprojection transform algorithmsを基にしています。

## 依存関係

- README記載のバージョン3.0.0はp5.js 2.xが必要です。

## 実行条件

- ビルド済みライブラリを使う場合は、p5.jsの後に `p5.mapper.min.js` をHTMLへ読み込みます。ソースからビルドする場合は `npm install` の後に `npm run build` を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- p5.js 2.xを用意し、READMEの「Library」にある例のように `p5.mapper.min.js` をp5.jsの後で読み込みます。利用例はREADMEのExamplesから確認できます。

## 変更履歴

- 2026-12-28: 初回登録
