---
name: "langgraph-jev"
genre: "agent-framework"
url: "https://github.com/iroy2000/langgraph-jev"
repo: "iroy2000/langgraph-jev"
license: "MIT"
stars: 3
language: "Python"
created: "2026-09-30"
updated: "2026-09-30"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 168
archived: false
flags: ["unverified"]
risk_notes: "JevのAPI料金、恒常的な無料枠、利用上限、カード要否は添付READMEに記載がなく不明。判断品質や費用削減効果の独立検証は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124821696972570672"]
fetched_at: "2026-12-27T12:15:20.452587+00:00"
---

# langgraph-jev

## 出来ること

- JevをLangGraphの判断ノード（JevNode）またはLangChain Runnable（JevRunnable）として使える。状態と型付きの質問を渡し、確率・confidence付きの選択、真偽、スコア等の結果を得て、アプリケーションコードで分岐やルーティングに使う。READMEは、Jevが文章を生成せず、WorkTicket自体も作成せず、判断結果をもとにチケットを組み立てるのはアプリ側だと説明している。

## 目的・背景

- 自由文生成や解析を介さず、型付き判断の結果をコードから直接利用するための統合。READMEでは、判断をJevに任せ、結果に基づくルーティングはアプリケーションコードで決定する構成を示す。投稿者はLLMより低コストで軽量な判断ができると述べているが、費用や性能の比較条件・独立測定は添付資料では確認できない。

## 依存関係

- READMEが明記する導入方法は `pip install langgraph-jev`。例の実行には `TYPESAFE_API_KEY` が必要。examples追加依存として `pip install "langgraph-jev[examples]"` と任意の `python-dotenv` による `.env` 利用を案内している。

## 実行条件

- READMEのCI対象はPython 3.11〜3.13。Jev APIキーを環境変数 `TYPESAFE_API_KEY` に設定して利用する。JevNode/JevRunnable等は構築時にHTTPクライアントを開くため、利用後にcloseするかコンテキストマネージャーを使うよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install langgraph-jev` を実行し、`TYPESAFE_API_KEY` を設定する。Pythonで `from langgraph_jev import JevNode, choice` を読み込み、`JevNode(questions={"route": choice(["coding", "support", "research"])})` のように質問を定義する。LangGraphでは `graph.add_node("jev", jev)` で追加できる。信頼度しきい値と `low_confidence="human_review"` を設定し、低信頼時のレビュー分岐を用意する例もREADMEにある。

## 変更履歴

- 2026-12-27: 初回登録
