---
name: "ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices"
genre: "article"
url: "https://arxiv.org/abs/2612.29160"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2134118274023776264"]
fetched_at: "2026-12-22T14:45:06.130545+00:00"
---

# ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices

## テーマ

- 端末内のMoE推論で、SSD・RAM・GPUメモリをまたいで重みを管理するLUMIと、会話のKVキャッシュを再利用するESPAの設計。

## 著者の主張

- 著者はDeepSeek-V4.1-Flashの2.00 bit/weight版で、12 GB GPU搭載機では9.38 tokens/s、iPhoneでは約1.5 tokens/sと報告。LUMIはGPUとホストのキャッシュを利用し、必要なエキスパートをSSDから読み出す。

## 裏取り・注意点

- 論文4.1–4.2節ではデコード200ステップ、各3回の中央値を報告。速度は著者の測定値であり、独立実測は未確認。実用性・再現性も未確認。モデル全体の重みはストレージを要し、12 GBだけに収まるという意味ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- https://arxiv.org/abs/2612.29160 — 書誌情報・公開日。https://arxiv.org/html/2612.29160 — 3.2節、4.1–4.2節、付録Cに設計と評価条件。

## 変更履歴

- 2026-12-22: 初回登録
