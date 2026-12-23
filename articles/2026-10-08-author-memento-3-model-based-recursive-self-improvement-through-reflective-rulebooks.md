---
name: "Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks"
genre: "article"
url: "https://arxiv.org/abs/2610.11794"
published: "2026-10-08"
flags: ["unverified"]
risk_notes: "ARC-AGI-3およびAtari Pongの成績は論文著者らの報告であり、ここでは独立に再現・検証していない。論文の手順と実用性も独立実測済みではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:28:09.240408+00:00"
---

# Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks

## テーマ

- 外部メモリに自然言語のルールブックと実行可能な環境モデルを保持し、未知の環境で得た観測に基づいて両者を更新するモデルベース学習手法。

## 著者の主張

- 著者らは、固定したLLMを使い、観測履歴から環境ルールの仮説をルールブックに記録し、それを予測・計画用コードに変換する継続ループを提案している。予測と実際の観測が食い違えば、ルールの改訂またはコードの修正を行う。更新を採用する条件は、コードがルールブックに忠実だとLLMが判定することと、記録済みの全遷移をリプレイして観測を再現すること。論文はARC-AGI-3とAtari Pongでの結果も報告している。

## 裏取り・注意点

- 手法の説明と実験結果はarXiv掲載論文で確認。実験成績は著者らの報告であり、独立検証結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（HTML本文・要旨・投稿履歴）。

## 変更履歴

- 2026-12-23: 初回登録
