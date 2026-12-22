---
name: "How Language Structure Shapes Cross-Lingual Model Merging"
genre: "article"
url: "https://arxiv.org/abs/2612.27812"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "実装・実用性・再現性は独立に確認していない。性能値や効果は論文著者の報告であり、独立実測として確認されたものではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/HEI/status/2134724708436164800"]
fetched_at: "2026-12-21T16:43:52.743082+00:00"
---

# How Language Structure Shapes Cross-Lingual Model Merging

## テーマ

- 英語のタスク専門モデルと言語専門モデルの重み差分を統合する際に、言語やTransformer層によって生じる干渉を調べ、差分の大きさを抑える統合方法を提案する論文。

## 著者の主張

- 著者は、各層で言語差分行列のL2ノルムをタスク差分のノルム以下に制限してから標準SCEを適用するSCE-Normを提案している。複数言語を同時に統合する場合は、先に言語差分の平均を取り、その後に同じ上限制限を適用する。また、外側の層をソフトに保護するDiag-SCE-Normも記述している。著者の実験報告では、SCE-Normが22件のMGSM評価で平均51.38%、Diag-SCE-Normが多言語対応バックボーンの18件で59.58%だった。これらは論文中の著者による結果の報告。

## 裏取り・注意点

- arXivの論文本文に手法の数式、評価設定、結果表が掲載されていることを確認した。手法の記述は出典として利用できるが、実装、実用性、再現性や性能値の独立検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v1、2026-12-17提出）: https://arxiv.org/html/2612.27812v1

## 変更履歴

- 2026-12-22: 初回登録
