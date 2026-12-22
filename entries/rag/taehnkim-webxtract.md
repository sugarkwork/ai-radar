---
name: "webxtract"
genre: "rag"
url: "https://github.com/taehnkim/webxtract"
repo: "taehnkim/webxtract"
license: "MIT"
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-22"
forks: 12
open_issues: 0
commit_cadence: "daily"
size_kb: 2558
archived: false
flags: ["unverified"]
risk_notes: "READMEはPythonを「unreleased」と記載する一方でpip導入例も掲載しているため、Pythonパッケージの公開・利用可能性は不明。ベンチマークと速度値は作者掲載の結果で、独立再現は未確認。"
stars: 204
commits_30d: 38
commits_90d: 38
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135283536467038677"]
fetched_at: "2026-12-22T08:07:45.961480+00:00"
---

# webxtract

## 出来ること

- READMEによると、raw HTMLから記事ページかどうかを判定し、タイトル、著者、公開日、本文テキストを抽出する。Node.js、Edge workers、ブラウザーで実行できると作者は説明している。抽出精度と速度の数値はREADME記載の作者評価であり、独立した実測結果ではない。

## 目的・背景

- 作者は、DOM構築用のjsdomやLLMを使わずにHTML記事情報を抽出する目的を掲げている。READMEには、500の未見ドメインで評価したとするベンチマークが掲載されている。測定結果の独立再現は確認していない。

## 依存関係

- READMEはJavaScript版についてruntime依存関係なしと説明している。Python版はunreleasedとの記載がある一方、pip install例も掲載されており、配布・利用可能状態は不明。

## 実行条件

- README記載ではNode.js 20以上に対応し、Edge workersおよびブラウザーでも実行可能。HTML文字列をextractへ渡す例があり、任意のurlコンテキストは「never fetched」と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JavaScript/TypeScriptでは `npm install webxtract` を実行し、`import { extract } from 'webxtract'` で読み込む。HTML文字列を `await extract(html, { url: 'https://example.org/blog/batched-writes' })` に渡すと、`title`、`authors`、`publishedAt`、`bodyText` などを含む結果を得る例がREADMEにある。

## 変更履歴

- 2026-12-22: 初回登録
