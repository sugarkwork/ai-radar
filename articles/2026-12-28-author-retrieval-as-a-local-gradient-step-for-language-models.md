---
name: "Retrieval as a Local Gradient Step for Language Models"
genre: "article"
url: "https://arxiv.org/abs/2612.44519"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "未検証。記載された性能は論文著者の報告であり、独立した再現性や実用環境での効果は確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138145558694899791"]
fetched_at: "2026-12-30T06:25:17.832892+00:00"
---

# Retrieval as a Local Gradient Step for Language Models

## テーマ

- LLMの重みを固定したまま、検索した文章に関連する学習時の勾配を推論時に利用する手法を扱う論文。

## 著者の主張

- 論文は、トークンごとの損失勾配を保存して近傍検索し、中間層に加える gradient memory と、凍結モデル・検索文章・gradient memory を組み合わせる Mixture of Retrieval Strategies（MoRS）を提案している。著者らは、2026年のニュースを使った実験で、データストアと13-gramを共有しない文章に対し、既存分野の忘却なしに継続事前学習（CPT）の改善量の95%を得たと報告している。これらは論文著者の報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、概要、提出日を確認。論文は2026-12-28提出、2026-12-29改訂。実用環境での動作や独立再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・概要・提出履歴: https://arxiv.org/abs/2612.44519

## 変更履歴

- 2026-12-30: 初回登録
