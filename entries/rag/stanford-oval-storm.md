---
name: "STORM / Co-STORM"
genre: "rag"
url: "https://github.com/stanford-oval/storm"
repo: "stanford-oval/storm"
license: "MIT"
stars: 31957
language: "Python"
created: "2024-03-24"
updated: "2025-09-30"
forks: 3025
open_issues: 122
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8212
archived: false
flags: ["unverified"]
risk_notes: "実際の品質・効果は利用する言語モデル、検索・取得モジュール、設定、入力トピックに依存する。README自身も生成記事には大幅な編集が必要な場合があると述べている。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:19:29.084435+00:00"
---

# STORM / Co-STORM

> 出典の確認日時: 2026-11-26 09:18 UTC ～ 2026-11-26 09:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- STORMはインターネット検索で情報を集め、アウトラインを作成した後、引用付きの長文記事を生成する。異なる視点からの質問と、外部情報に基づくライター役・専門家役の模擬対話を使って調査を進める。Co-STORMは人間と複数のAI役が協働して情報を整理し、動的なマインドマップを作成する。

## 目的・背景

- 長文記事の調査・執筆前段階における情報収集、論点の整理、アウトライン作成を支援する。READMEは、生成記事は出版可能な完成稿とは限らず、経験あるWikipedia編集者には事前執筆の段階で役立ったと説明している。これはREADMEに記された説明であり、独立した効果検証ではない。

## 依存関係

- Pythonパッケージ `knowledge-storm` を利用する。README記載のAPIは、言語モデルと埋め込みモデルにLiteLLM対応プロバイダー、検索・取得にYouRM、BingSearch、VectorRM、SerperRM、BraveRM、SearXNG、DuckDuckGoSearchRM、TavilySearchRM、GoogleSearch、AzureAISearchなどを挙げている。利用には言語モデルと情報取得モジュールの設定が必要。

## 実行条件

- READMEのソースインストール手順はPython 3.11のconda環境を作成し、`pip install -r requirements.txt` を実行する。ライブラリは `pip install knowledge-storm` でも導入できる。実行例ではOpenAI APIキーとYou.com検索用APIキーを設定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`pip install knowledge-storm` で導入する。使用する言語モデルと検索・取得モジュールを設定して `STORMWikiRunner` を作成し、`run(topic=..., do_research=True, do_generate_outline=True, do_generate_article=True, do_polish_article=True)` を実行する。実行例はOpenAIモデルとYou.com検索を使用し、それぞれのAPIキーを必要とする。

## 変更履歴

- 2026-12-05: 初回登録
