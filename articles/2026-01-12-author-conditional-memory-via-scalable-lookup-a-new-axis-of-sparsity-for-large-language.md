---
name: "Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models"
genre: "article"
url: "https://arxiv.org/abs/2601.07372"
published: "2026-01-12"
flags: ["unverified"]
risk_notes: "性能向上や実行時オーバーヘッドに関する数値は論文著者らの報告であり、独立した再現・検証は確認していない。実用時の再現性も未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124005392464113910"]
fetched_at: "2026-12-26T09:19:09.152627+00:00"
---

# Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models

## テーマ

- 大規模言語モデルの疎性を、Mixture-of-Experts（MoE）による条件付き計算に加えて、知識を検索する条件付きメモリで拡張する研究。著者らはN-gram埋め込みを現代化したEngramを提案し、MoEと静的メモリへの資源配分を検討している。

## 著者の主張

- 論文では、Engramを27Bパラメータまで拡張し、同一パラメータ数・FLOPsのMoEベースラインを上回ったと報告。知識検索、推論、コード・数学、長文脈検索の評価値も提示し、決定的なアドレス指定を使ったホストメモリからの先読みはオーバーヘッドが小さいと述べている。

## 裏取り・注意点

- これらの性能値と効率に関する説明は論文著者らによる報告。独立した再現や実運用での検証は確認していないため、結果の適用範囲と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載ページと論文本文。

## 変更履歴

- 2026-12-26: 初回登録
