---
name: "Soft Spatial Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2609.38717"
published: "2026-09-30"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138466802334146797"]
fetched_at: "2026-12-31T04:57:25.218538+00:00"
---

# Soft Spatial Reasoning

## テーマ

- 大規模視覚言語モデル（LVLM）の空間推論において、離散トークンを順に選ぶChain-of-Thought（CoT）に代わり、中間推論状態をトークン埋め込みの混合による連続的な「soft state」として扱う手法を提案する。

## 著者の主張

- 著者らは、AdaptSoftという制御器が隠れ状態と予測不確実性を使い、推論ステップごとにsoftnessを調整すると説明している。また、中間推論の教師信号を使わずに制御器を学習するgradient-alignment目的を提案し、複数の空間ベンチマークで同一バックボーンのhard CoTおよび固定soft CoTなどを上回ったと報告している。これらは論文中の著者らの主張であり、独立実測ではない。

## 裏取り・注意点

- arXivの要旨、著者、投稿履歴を確認。論文は2026-09-30に初回投稿され、2026-12-25にv2へ改訂されている。ベンチマークの詳細や再現条件は論文本文を参照のこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2609.38717

## 変更履歴

- 2026-12-31: 初回登録
