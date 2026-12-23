---
name: "GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings"
genre: "rag"
url: "https://arxiv.org/abs/2612.36676"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135708653181075461"]
fetched_at: "2026-12-23T12:18:34.394431+00:00"
---

# GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings

## テーマ

- 化学プロセス産業の技術文書、設備情報、センサー履歴を対象とするGraphRAGの研究。既存の構造化データからNeo4jに知識グラフを構築し、関連文書を絞り込んで検索する。

## 著者の主張

- 著者は、質問をCypherに変換してグラフを検索し、関連文書内で密検索とBM25をRRFで統合、取得したチャンクの親セクションを回答生成に渡す構成を説明する。動的ワークフローではグラフ、ベクトル検索、センサーDBを選択し、回答をLLMで検査する。GuBench全300問でGPT-OSS-120Bを使い、厳密正解率91.7%を報告。KG・センサーDBと通常RAGの組み合わせは68.3%だった。

## 裏取り・注意点

- 論文記載の結果であり、独立実測は未実施。評価対象は単一の化学処理施設で、他施設への一般化は未検証。300問のうち公開すると著者が述べる匿名化部分集合は200問。グラフ構築には事前の技術作業が必要。表の分割による行列関係の消失や、隣接行の値を回答に使う誤りも報告されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv v1、Bayramliほか、2026年12月22日。手法は3節、評価は4–5節、限界はLimitationsを参照。https://arxiv.org/abs/2612.36676v1

## 変更履歴

- 2026-12-23: 初回登録
