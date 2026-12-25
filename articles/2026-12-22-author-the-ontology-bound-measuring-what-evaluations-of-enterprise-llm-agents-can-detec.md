---
name: "The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect"
genre: "eval"
url: "https://arxiv.org/abs/2612.40776"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "論文の実験結果・効果は著者らの報告であり、独立した再現・検証は確認していない。 arXiv掲載ページではIEEE Transactions on Software Engineeringへの投稿中とされている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/arnaudmercier/status/2136581433321754949"]
fetched_at: "2026-12-25T23:44:56.281316+00:00"
---

# The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect

## テーマ

- 企業データ上のLLMエージェント評価で、評価用オントロジーが記述できるエラーの範囲が、評価で検出できるエラーの範囲を制約するという「ontology bound」を定式化する。

## 著者の主張

- 著者らは Evalogy について、構造・振る舞い・ガバナンスを型付きオントロジーとして表し、固定ルールでテストを導出し、各テストに依存するオントロジー要素を記録して決定的に採点する仕組みだと説明する。欠落オントロジーによる検出損失は、同じ保存済み実行結果を使い、同数のランダム削除（必要に応じてテスト群も一致させる）と比較して評価する。論文の実験では、299件の導出テストで、無視した要素に対応するテスト群で固定戦略が失敗し、36件のクラス削除のうち23件で偶然削除より有意に多く検出が失われたと報告している。

## 裏取り・注意点

- 手順と数値は論文本文で確認した著者らの説明・結果であり、独立実測や再現結果ではない。著者ら自身、事前登録した5モデルのパネルではオントロジーをエージェントに与えても関連する利益は確認できず、採点器の不具合修正後の再採点で一部モデルに改善が見られた点は探索的結果として区別している。評価設計の提案・実験報告として読む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v1）。arXiv掲載情報では2026-12-22提出、IEEE Transactions on Software Engineeringへ投稿中。

## 変更履歴

- 2026-12-25: 初回登録
