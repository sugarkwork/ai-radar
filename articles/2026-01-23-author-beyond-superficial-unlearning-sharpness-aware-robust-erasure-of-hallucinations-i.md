---
name: "Beyond Superficial Unlearning: Sharpness-Aware Robust Erasure of Hallucinations in Multimodal LLMs"
genre: "article"
url: "https://arxiv.org/abs/2601.16527"
published: "2026-01-23"
flags: ["unverified"]
risk_notes: "効果は論文著者らの実験報告に基づく。独立した再現・実機検証は確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138464927476064541"]
fetched_at: "2026-12-31T04:59:38.710646+00:00"
---

# Beyond Superficial Unlearning: Sharpness-Aware Robust Erasure of Hallucinations in Multimodal LLMs

## テーマ

- マルチモーダルLLMにおける物体幻覚のアンラーニングと、軽量な再学習やパラメータ更新後にも抑制を保つ方法。

## 著者の主張

- 著者らは、従来の消去法では幻覚抑制が表面的で、再学習で再発し得ると述べる。提案するSAREは対象を絞ったmin-max最適化とTargeted-SAMで、幻覚概念周辺の損失地形を平坦化する設計。要旨では、ベースラインより消去効果が高く、一般的な生成品質を保ち、再学習やパラメータ更新後も幻覚抑制を維持したと報告している。これらは著者らによる実験結果の主張。

## 裏取り・注意点

- arXivの要旨と投稿履歴を確認。独立した再現結果や実機での動作確認は確認していないため、効果の一般化は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2601.16527

## 変更履歴

- 2026-12-31: 初回登録
