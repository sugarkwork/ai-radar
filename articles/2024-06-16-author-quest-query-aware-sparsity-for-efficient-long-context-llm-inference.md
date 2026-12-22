---
name: "Quest: Query-Aware Sparsity for Efficient Long-Context LLM Inference"
genre: "article"
url: "https://arxiv.org/abs/2406.10774"
published: "2024-06-16"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122480816433377340"]
fetched_at: "2026-12-22T10:37:15.478099+00:00"
---

# Quest: Query-Aware Sparsity for Efficient Long-Context LLM Inference

## テーマ

- 長文脈LLMのself-attentionでKV cacheを読み込むコストを抑える、query-awareなKV cacheページ選択手法Questを扱う論文。

## 著者の主張

- 論文の要旨によると、QuestはKV cacheページ内のKeyの最小値・最大値を追跡し、Queryベクトルを使ってページの重要度を推定してTop-Kページだけをattentionに読み込む。著者らは、self-attentionを最大2.23倍高速化し、推論レイテンシを7.03倍削減、長距離依存タスクで精度低下はわずかと報告している。これらは論文著者らの評価結果であり、独立実測ではない。

## 裏取り・注意点

- arXivの書誌情報で初回投稿日を2024-06-16、改訂版を2024-08-26と確認。論文要旨にある性能値の詳細な実験条件・再現性はこの要約だけでは判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2406.10774

## 変更履歴

- 2026-12-22: 初回登録
