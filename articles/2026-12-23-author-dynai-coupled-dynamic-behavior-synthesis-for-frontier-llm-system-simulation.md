---
name: "DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation"
genre: "article"
url: "https://arxiv.org/abs/2612.38243"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "論文が報告する性能値・結果について、独立した再現や実用環境での有効性は今回確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136141820048408853"]
fetched_at: "2026-12-24T18:17:18.481920+00:00"
---

# DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation

## テーマ

- LLMのMoEルーティング、リクエスト間のPrefix KV再利用、Dynamic Sparse Attentionのページ選択、Speculative Decodingのドラフト受理といった動的挙動を扱い、システムシミュレーション用のトレースを生成する手法。

## 著者の主張

- 著者らは、DynAIを挙動抽出（DynAI-Extract）とトレース合成（DynAI-Synth）からなる二段階の枠組みとして提示し、DynAI-Bridge経由でハードウェア構成可能なシミュレータに接続すると説明している。要旨では、最大671Bパラメータのモデルからの抽出、CPU上で最大318K tok/sの合成、4つのMoEモデルを使った評価でP99ステップ遅延誤差を改善し、HBM-HBF設計空間探索で構成ランキングの一致率100%を得たと報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、提出日、要旨を確認。手法の段階構成と数値は要旨に記載された著者の報告であり、独立実測や再現性の確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.38243

## 変更履歴

- 2026-12-24: 初回登録
