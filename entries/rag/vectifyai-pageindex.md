---
name: "PageIndex"
genre: "rag"
url: "https://github.com/VectifyAI/PageIndex"
repo: "VectifyAI/PageIndex"
license: "MIT"
stars: 40965
language: "Python"
created: "2025-04-01"
updated: "2026-12-11"
forks: 3512
open_issues: 193
commits_30d: 64
commit_cadence: "daily"
commits_90d: 100
size_kb: 35139
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるFinanceBench 98.7%、Vector RAG約50%、ページあたり約$0.001という数値は、確認したREADMEでは裏付けられない。README記載の機能・手順も実用性や再現性は独立検証していない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/thisguyknowsai/status/2131691092630499435"]
fetched_at: "2026-12-12T15:28:51.832402+00:00"
---

# PageIndex

## 出来ること

- 公式READMEはPageIndexを、文書ごとのツリー構造インデックスを作り、LLMがツリーを検索して情報を取得する、ベクトルDBとチャンク分割を使わないRAGエンジンと説明している。ローカル版はテキストPDFに対応し、Cloud版はテキスト・スキャン・画像を含む文書に対応すると記載されている。これらはREADMEの説明であり、独立した性能検証ではない。

## 目的・背景

- READMEは、意味的類似度による検索では長く複雑な専門文書で関連情報を取り逃したり、類似していても関連しない情報を返したりする課題を挙げ、ツリー上をLLMの推論で検索する方式を紹介している。

## 依存関係

- QuickstartはPythonパッケージpageindexとOPENAI_API_KEYを使う。READMEにはClaude Code経由の利用方法も記載されている。

## 実行条件

- READMEのQuickstartはテキストPDFを対象とするローカル利用例。Cloud利用にはPAGEINDEX_API_KEYとOPENAI_API_KEYを設定する例がある。ローカルとCloudで対応文書形式や保存場所が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartでは、`pip install -U pageindex`で導入し、`from pageindex import PageIndexClient`を読み込む。`OPENAI_API_KEY`を設定して`PageIndexClient(index="gpt-6-luna", chat="gpt-6.2-sol")`を作成し、`client.submit_document("report.pdf")["doc_id"]`で文書を送信、`client.chat("What was the 2023 operating margin?", doc_id=doc_id)`で質問する。記載されたモデル名や手順の再現性は独立検証していない。

## 変更履歴

- 2026-12-12: 初回登録
