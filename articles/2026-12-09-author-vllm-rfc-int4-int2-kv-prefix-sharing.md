---
name: "vLLM RFC: INT4/INT2 量子化 KV キャッシュと prefix sharing の統合案"
genre: "article"
url: "https://github.com/vllm-project/vllm/issues/73088"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "4×のKV容量と1.78×のdecode高速化はRFC投稿者の報告であり、独立実測ではない。投稿ではNVIDIA T4・単一attention layerの条件が示され、詳細手順・ログとして作者のSTATUS.mdとKaggle実行が案内されているが、この確認では実行・再現していない。vLLMへの統合は提案段階。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2132315205522817519"]
fetched_at: "2026-12-26T20:28:59.317280+00:00"
---

# vLLM RFC: INT4/INT2 量子化 KV キャッシュと prefix sharing の統合案

## テーマ

- HL-HexCoreのINT4/INT2量子化KVキャッシュ、paged allocator、prefix sharing、paged-attention kernelをvLLMへ接続するためのRFC。

## 著者の主張

- 投稿者は、T4上でbatch 32・sequence 512の単一attention layer実行時に、FP16のdecode latency 2,196 µsに対してINT4が1,237 µs（1.78×）、KV bytes/tokenが4,096 Bから1,024 Bになったと報告。INT2は512 B/tokenのレイアウトとkernelを検証したと記載し、8k tokens/sequence・KV予算10 GBの容量をFP16 320、INT4 1,280、INT2 2,560とする。統合方法について既存scheduler下のbackendまたはsidecar案を質問している。

## 裏取り・注意点

- RFC本文には計測条件と数値が掲載され、作者のSTATUS.mdにはT4 head-to-headの記録と実行コマンドがある。これらは作者側の報告・資料であり、この確認では実行や独立検証をしていない。RFCは統合を検討する提案で、vLLMへの実装済み機能を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- RFC本文（提案、計測条件、数値、公開日）: https://github.com/vllm-project/vllm/issues/73088
作者のベンチマーク状況・実行案内: https://github.com/HappyLite-AI/HL-HexCore/blob/main/benchmarks/STATUS.md

## 変更履歴

- 2026-12-26: 初回登録
