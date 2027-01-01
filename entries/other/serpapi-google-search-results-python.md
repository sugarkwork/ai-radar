---
name: "Google Search Results in Python"
genre: "other"
url: "https://github.com/serpapi/google-search-results-python"
repo: "serpapi/google-search-results-python"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEは本パッケージをdeprecatedとし、後継のserpapi-pythonへの移行を推奨している。SerpApi APIキーが必要。サービスの料金・利用条件は添付READMEでは確認できない。"
stars: 765
forks: 114
open_issues: 0
size_kb: 197
language: "Python"
created: "2018-01-10"
updated: "2026-11-25"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/DivyanshT91162/status/2138265793129537845"]
fetched_at: "2027-01-01T22:09:07.980741+00:00"
---

# Google Search Results in Python

## 出来ること

- SerpApiサービスを通じてGoogle、Bing、Baidu、Yandex、Yahooなどの検索結果を取得し、JSONやPythonの辞書・オブジェクトとして扱える。READMEには検索結果の取得に加え、Location API、Search Archive API、Account APIの例もある。

## 目的・背景

- SerpApiへのリクエストを整形・実行し、サービスが返すJSONを解析してPythonから利用するためのライブラリ。READMEは本パッケージをdeprecatedとし、後継実装への移行を推奨している。

## 依存関係

- README記載の導入方法は `pip install google-search-results`。SerpApiサービスを使うためのAPIキーが必要。

## 実行条件

- READMEにはPython 3.7以上と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install google-search-results` で導入する。2. `from serpapi import GoogleSearch` を読み込む。3. `GoogleSearch({"q": "coffee", "api_key": "自分のAPIキー"})` のように検索語とAPIキーを渡す。4. `search.get_dict()` で結果を取得する。

## 変更履歴

- 2027-01-01: 初回登録
