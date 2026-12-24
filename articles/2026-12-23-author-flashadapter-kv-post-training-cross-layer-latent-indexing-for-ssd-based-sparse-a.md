---
name: "FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving"
genre: "article"
url: "https://arxiv.org/abs/2612.39343"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "論文記載の性能値・効果は著者らの報告で、独立した実測としては確認していない。実用環境での動作および再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136146228291186735"]
fetched_at: "2026-12-24T18:01:37.855158+00:00"
---

# FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving

## テーマ

- 長文コンテキストのLLM servingで、KV cacheをGPU HBM外のNVMe SSDへ退避しながら疎なAttentionを行う際のインデックス設計と読み出し遅延への対処を扱う。

## 著者の主張

- 著者らはFlashAdapter-KVとして、ヘッドを保持したクロスレイヤー共有INT4 anchor latent keys、Pre-RoPE soft-probe pooling、蒸留、io_uringとO_DIRECTを用いる非同期SSD engineを提案している。論文の要旨では、凍結したQwen3-8B上の評価としてRULERやLong-CoT AIMEの結果、128K・B=32でのNVMe decoding速度を報告している。これらは著者らの報告値であり、独立検証済みの結果ではない。

## 裏取り・注意点

- arXivの掲載情報で題名、著者、投稿日および論文要旨を確認。本文は設計と評価条件を説明する技術資料として参照できる。記載された性能や効果の再現性、実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.39343

## 変更履歴

- 2026-12-24: 初回登録
