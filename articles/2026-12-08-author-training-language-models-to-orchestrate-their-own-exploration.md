---
name: "Training Language Models to Orchestrate Their Own Exploration"
genre: "agent-framework"
url: "https://arxiv.org/abs/2612.13552"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "性能やスケーリングに関する記述は論文著者の報告であり、この確認では独立検証していない。arXivのプレプリント v1。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131364374602486121"]
fetched_at: "2026-12-27T17:34:07.331470+00:00"
---

# Training Language Models to Orchestrate Their Own Exploration

## テーマ

- LLMに複数エージェントの探索を調整させるための学習手法 LOrE（Learning to Orchestrate Exploration）を提案する研究論文。

## 著者の主張

- 著者らは、長いChain-of-Thoughtで既出の方針を繰り返し検討する「exploration contraction」と、既存LLMによるマルチエージェント探索の調整上の問題を指摘。LOrEでは、探索行動を身につけさせる合成ロールアウトでの中間学習に続き、下流タスク報酬と探索ボーナスを組み合わせた複数ターンの強化学習でオーケストレーターを最適化すると説明している。9B・27Bモデルのベンチマーク結果も著者らが報告している。

## 裏取り・注意点

- arXivの論文ページでタイトル、要旨、投稿日、preprint v1を確認。学習手順の記載は論文自体を出典とする。性能結果は著者の報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.13552

## 変更履歴

- 2026-12-27: 初回登録
