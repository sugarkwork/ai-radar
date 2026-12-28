---
name: "Addressable Recall Compaction (ARC) for Long Context-Window Control in AI Agents"
genre: "article"
url: "https://arxiv.org/abs/2607.25066"
published: "2026-07-27"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/yuma_1_or/status/2130879236353429531"]
fetched_at: "2026-12-28T04:49:44.039346+00:00"
---

# Addressable Recall Compaction (ARC) for Long Context-Window Control in AI Agents

## テーマ

- AIエージェントの長い履歴を、内容を捨てずにアクティブなコンテキストから退避し、必要な情報を後から参照可能にする Addressable Recall Compaction（ARC）の設計と評価。

## 著者の主張

- 著者らは、ツール観測を追記型のID参照可能なログに保存し、古い観測をコンパクトな引用に置き換え、エージェントが必要時に元の内容を要求する方式を提案。論文の評価では、Needle-in-a-Haystackで平均完全一致回答精度99.40%（比較対象の最良ベースライン88.12%）、LongBench-v2 Hardで平均精度29.97%（最良ベースライン28.25%）と報告している。これは論文内の実験結果であり、あらゆるモデルや運用環境での性能を示すものではない。

## 裏取り・注意点

- arXiv本文で手法、モデル設定、ベンチマーク結果を確認。実験はQwen3系で行われ、他のトークナイザー、推論スタイル、リコール規約への一般化は未確認と著者らが記載。また引用自体に固定のトークンオーバーヘッドがある。論文は手法・評価を記した一次資料だが、ここでは実装を実行しておらず、実用環境での再現性・効果は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2607.25066
HTML本文: https://arxiv.org/html/2607.25066
実装の案内（別資料）: https://github.com/FujitsuResearch/OneCompression

## 変更履歴

- 2026-12-28: 初回登録
