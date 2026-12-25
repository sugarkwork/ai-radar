---
name: "BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation"
genre: "rag"
url: "https://arxiv.org/abs/2612.38516"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136153316451078642"]
fetched_at: "2026-12-25T03:45:27.680400+00:00"
---

# BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation

## テーマ

- 知識グラフのコミュニティ構造を利用し、複数段階の質問に必要な証拠を適応的に検索するBayesianRAGを提案する論文。

## 著者の主張

- 著者らは、エンティティと文のグラフからコミュニティを検出し、質問をコミュニティに対応付けて質問木を構築する。各ノードの回答可能性と元の質問への貢献度を区別し、信念伝播で全体の回答可能性を推定する。Expected Posterior Improvementに基づいて追加検索するノードを選択する。著者らは4つのマルチホップQAベンチマークで回答品質と証拠再現率が改善したと報告している。

## 裏取り・注意点

- arXiv v1の第3節と付録Aに手法と推論手順が記載されている。性能改善は著者による実験報告で、独立再現は未確認。本文では証拠信号の条件付き独立を近似し、検索ノイズや冗長性が極端な場合に推定が不正確になり得ると説明している。追加計算を伴う設計である。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mu, Zhao, Xu, BayesianRAG, arXiv:2612.38516v1（2026-12-23）。書誌情報 https://arxiv.org/abs/2612.38516 本文 https://arxiv.org/html/2612.38516v1

## 変更履歴

- 2026-12-25: 初回登録
