---
name: "MemOnce: A Scalable Memory Architecture for Large Language Models"
genre: "article"
url: "https://arxiv.org/abs/2611.27973"
published: "2026-11-20"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2125862119853953492"]
fetched_at: "2026-12-31T00:45:36.541195+00:00"
---

# MemOnce: A Scalable Memory Architecture for Large Language Models

## テーマ

- 長い文脈を扱うLLMのメモリ状態を保存・検索するアーキテクチャ、MemOnceを提案する研究論文。

## 著者の主張

- 著者らは、最終層の隠れ状態の一部を圧縮メモリとして保持し、必要時にKV cacheへ復元するMemory encoder-decoderと、検索したメモリのインデックスを複数層で共有するMemory sparse attentionを提案している。論文の要旨では、Qwen3.5-4Bを適応した1Mトークンの評価で、メモリ状態キャッシュを1,313分の1、prefill latencyを6.9分の1にし、スループットを3.5倍にしたと報告している。これらは論文著者による報告値。

## 裏取り・注意点

- 構成の概要と数値はarXiv掲載論文の要旨で確認。数値は著者らの実験報告であり、独立した再現や実環境での動作確認を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.27973

## 変更履歴

- 2026-12-31: 初回登録
