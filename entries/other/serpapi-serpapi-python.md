---
name: "SerpApi Python Library"
genre: "other"
url: "https://github.com/serpapi/serpapi-python"
flags: ["unverified"]
risk_notes: "READMEには無料プランへの登録リンクがあるが、無料枠の継続性、上限、料金条件は記載されていない。"
repo: "serpapi/serpapi-python"
stars: 193
forks: 37
open_issues: 7
size_kb: 1273
language: "Python"
created: "2022-03-21"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/DivyanshT91162/status/2138265793129537845"]
fetched_at: "2027-01-01T22:08:45.068741+00:00"
---

# SerpApi Python Library

## 出来ること

- PythonからSerpApiを呼び出し、Googleなどの検索結果を取得できる。結果は既定でdict風のSerpResultsとして扱え、MarkdownまたはHTML形式も指定できる。READMEにはImage、Location、Search Archive、Account API向けメソッドと、ページの抽出・URL発見・クロールを行うclient.extract()も記載されている。

## 目的・背景

- SerpApiの検索データをAIワークフロー、RAG、ファインチューニング、Pythonアプリケーションに統合するための公式Python SDK。

## 依存関係

- 非同期クライアントはPython 3.11以降とasync追加機能が必要。READMEに記載された導入方法は pip install "serpapi[async]"。

## 実行条件

- READMEではPython 3.6以降が必要とされている。利用にはSerpApiアカウントとAPIキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境で pip install serpapi を実行し、SerpApiアカウントを作成してAPIキーを取得する。キーをSERPAPI_KEY環境変数に設定し、serpapi.Client(api_key=os.environ["SERPAPI_KEY"])を作成してclient.search(engine="google", q="coffee")を呼び出す。

## 変更履歴

- 2027-01-01: 初回登録
