---
name: "Fuse.js"
genre: "rag"
url: "https://github.com/krisk/Fuse"
repo: "krisk/Fuse"
stars: 20555
forks: 840
open_issues: 10
size_kb: 13326
language: "JavaScript"
created: "2012-05-28"
updated: "2026-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 56
commits_90d: 56
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:59:55.401425+00:00"
---

# Fuse.js

## 出来ること

- 曖昧検索、誤字許容、複数フィールドの重み付け、論理検索、トークン検索を提供する。ブラウザーとサーバーで利用できる。

## 目的・背景

- 専用検索バックエンドを利用できない環境で、小規模から中規模のデータを検索するためのライブラリ。READMEでは近似文字列照合にMyers系アルゴリズムを使用すると説明している。

## 依存関係

- READMEでは外部依存なしと説明されている。Web Workers版では関数を値に取る設定を利用できない。

## 実行条件

- JavaScriptから利用可能。Extended、Logical、Token検索にはFullビルドが必要。Basicビルドは曖昧検索のみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install fuse.js` を実行し、`import Fuse from 'fuse.js'` で読み込む。`const fuse = new Fuse(books, { keys: ['title', 'author'] })` で索引を作り、`fuse.search('javscript')` で検索する。

## 変更履歴

- 2026-12-20: 初回登録
