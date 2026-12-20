---
name: "search-index"
genre: "rag"
url: "https://github.com/fergiemcdowall/search-index"
flags: ["unverified"]
risk_notes: "投稿にある文書間の矛盾や日付の誤りの検出機能はREADMEでは確認できない。日本語対応、詳細な実行条件、依存関係は添付READMEでは不明。"
repo: "fergiemcdowall/search-index"
stars: 1420
forks: 147
open_issues: 12
size_kb: 22448
language: "JavaScript"
created: "2013-07-04"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T21:00:02.936281+00:00"
---

# search-index

## 出来ること

- READMEによると、ブラウザーとNode.jsで利用できる永続的な全文検索ライブラリ。PUTで文書を登録し、QUERYで検索結果を取得する。ネットワーク障害に強い設計と説明されている。

## 目的・背景

- 文書を索引に登録して全文検索する用途のライブラリ。投稿では複数のツールを組み合わせたブラウザー内文書検索の一部として紹介されている。

## 依存関係

- READMEではsearch-indexパッケージをインポートする。追加の依存関係は添付READMEに記載がない。

## 実行条件

- READMEはブラウザーとNode.jsを対象とする。対応バージョンや必要なストレージ容量は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `import { SearchIndex } from 'search-index'` で読み込み、`const { PUT, QUERY } = new SearchIndex(options)` で初期化する。`await PUT(documents)` で登録し、`const results = await QUERY(query)` で検索する。options、documents、queryの形式はREADMEからリンクされたAPI文書を参照する。

## 変更履歴

- 2026-12-20: 初回登録
