---
name: "Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning"
genre: "article"
url: "https://mbzuai-oryx.github.io/LoopedWSP/"
published: "2026-11-23"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2137805823548244354"]
fetched_at: "2026-12-29T09:34:41.726563+00:00"
---

# Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

## テーマ

- LLMにアルゴリズムの一段階を小型Transformerの重みとして直接設計させ、同じブロックを反復して長い計算を行う「Looped Weight-Space Programming」の研究記事。迷路探索を中心に、設計方法、比較実験、プロンプトと重みへのリンクを掲載している。

## 著者の主張

- 著者らによると、Claude Opus 5.5が勾配学習なしで設計した19,936個の重みを持つモデルは、Maze-Hardのテスト迷路で最短経路を100%正解した。Claudeによる直接のテキスト回答は同ベンチマークの先頭50問で26%だった。ランダムに初期化した同じ構造の勾配学習では、著者らの試行で正答率0%だったと報告している。別セッションで重みの上限を設定した928パラメータのモデルも100%を達成したという。

## 裏取り・注意点

- unverified：数値は著者らによる報告であり、実用性・再現性は独立に確認していない。直接回答の26%と設計モデルの100%は評価対象数と実行方法が異なる。勾配法の0%も記事に記載された学習条件での結果であり、あらゆる学習方法の限界を意味しない。記事では探索方法を伝えるプロンプトで直接回答が48%になったことも報告している。公式READMEにも重みとプロンプトの公開が記載され、実行にはPython 3とNumPyが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 研究記事：https://mbzuai-oryx.github.io/LoopedWSP/
関連する公式リポジトリ：https://github.com/mbzuai-oryx/LoopedWSP

## 変更履歴

- 2026-12-29: 初回登録
