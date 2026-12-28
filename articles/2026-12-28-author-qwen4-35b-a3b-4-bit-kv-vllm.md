---
name: "Qwen4 35B-A3Bの4-bit KVキャッシュに関する投稿とvLLM公式解説"
genre: "model-serving"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yf9yel/qwen4_35b3b_was_trained_for_4bit_kv_cache_yeahhhhh/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "投稿者はコードのバグ発見に使えたと述べているが、使用した実行環境・評価条件・比較方法は投稿本文に記載されていない。性能や出力品質への一般化は確認できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130802684412260480"]
fetched_at: "2026-12-28T07:54:56.464515+00:00"
---

# Qwen4 35B-A3Bの4-bit KVキャッシュに関する投稿とvLLM公式解説

## テーマ

- Qwen4-35B-A3BのKVキャッシュ形式と、NVFP4キャッシュを使う際のメモリ使用量に関する投稿。

## 著者の主張

- 投稿者は、vLLMの告知で「QSA層10層のみがNVFP4のKVキャッシュを保持し、Gated DeltaNet層30層は固定サイズの状態を保持する」と紹介している。また、投稿者自身は4-bit KVキャッシュでコードのバグ発見に使えたため、その設定を続ける意向だと述べている。後者は投稿者の利用報告であり、独立評価ではない。

## 裏取り・注意点

- vLLM公式記事は、Qwen4-35B-A3Bの40層がGated DeltaNet層30層とQwen Sparse Attention層10層で構成され、NVFP4 KVキャッシュ向けに学習されたと説明する。公式記事の案内コマンドには `--kv-cache-dtype nvfp4` と `--attention-config.indexer_kv_dtype fp8` が含まれる。公式記事ではNVFP4キャッシュがBF16より3.6倍小さく、100万トークンのコンテキストで8 GiBと説明されている。これはvLLM側の公式説明で、投稿者の利用報告を独立に検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Reddit投稿](https://www.reddit.com/r/LocalLLaMA/comments/1yf9yel/qwen4_35b3b_was_trained_for_4bit_kv_cache_yeahhhhh/)

[vLLM公式記事「Qwen4-35B-A3B on vLLM: Day-0 Support」](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)

## 変更履歴

- 2026-12-28: 初回登録
