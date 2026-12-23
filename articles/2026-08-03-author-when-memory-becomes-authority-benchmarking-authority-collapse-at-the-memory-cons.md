---
name: "When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary"
genre: "article"
url: "https://arxiv.org/abs/2608.01679"
published: "2026-08-03"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:26:55.664528+00:00"
---

# When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary

## テーマ

- エージェントの永続メモリ統合で、主張そのものを保持しながら、その情報源が持つ利用上の権限や制約を失う「authority collapse」を評価する研究。

## 著者の主張

- 著者らは、主張と後続タスクを固定し情報源の権限だけを変えるAuthMem-Benchを導入したと説明している。要旨によると、7つのメモリ統合器と7つのLLMバックエンドの49構成中48構成でauthority collapseを観測した。また、権限メタデータなしの条件では制御された行動評価における無許可行動率が平均50.3%、自動予測した権限ラベルを保持するend-to-end評価では16.9%から0.0%に低下し、通常タスクの成功率はほぼ変わらなかったと報告している。これらは論文の実験条件における著者報告であり、一般の製品や運用環境での効果を示すものではない。

## 裏取り・注意点

- arXivの一次資料でタイトル、著者、要旨、提出日を確認した。研究論文はメモリ統合問題と評価・緩和方法の概要を示す。投稿文にある「a note never becomes a command」という表現は投稿側の要約であり、論文の具体的な実装手順として確認したものではない。個別システムでの実用性や再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv: https://arxiv.org/abs/2608.01679

## 変更履歴

- 2026-12-23: 初回登録
