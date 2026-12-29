---
name: "Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution"
genre: "eval"
url: "https://arxiv.org/abs/2612.44623"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138004015774302619"]
fetched_at: "2026-12-29T23:07:45.937634+00:00"
---

# Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution

## テーマ

- 自然言語の指示に従うLLMエージェントについて、指定した分岐経路を通るか、経路上で規則に従うかを調べるテスト手法AgentGoの研究論文。

## 著者の主張

- 著者らは、エージェントの制御フローグラフ上で対象経路を分岐判断の列として表し、Z3で条件を解いてテスト用プロンプトを生成する手法を提案している。実行後はトレースをグラフに照合し、3つの判定器で経路逸脱や実行違反などを区別する。269件の指示と4,808回の実行による実験で、対象経路への到達率が比較対象の58.0%から88.2%になり、検出したエージェントの不具合が2.07倍になったと報告している。

## 裏取り・注意点

- arXivの要旨で手法と実験結果の報告を確認した。数値は著者らの実験条件における主張であり、独立検証された結果や一般的な性能保証ではない。実用性と再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文のarXiv掲載ページ](https://arxiv.org/abs/2612.44623)（Jincheng Wang、Min Zheng、2026年12月28日提出）

## 変更履歴

- 2026-12-29: 初回登録
