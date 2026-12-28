---
name: "Qwen4-35B-A3BのvLLM対応：KVキャッシュと推論最適化"
genre: "model-serving"
url: "https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "性能値と実装説明は記事の著者による報告であり、独立した再現確認はしていない。記事で示された測定条件は個別のGPU・設定に依存する。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130802684412260480"]
fetched_at: "2026-12-28T07:54:29.599017+00:00"
---

# Qwen4-35B-A3BのvLLM対応：KVキャッシュと推論最適化

## テーマ

- vLLMでQwen4-35B-A3Bをサービングする際のモデル構成と推論最適化。NVIDIA向け・AMD向けDocker起動例、NVFP4 KVキャッシュ、MTP、CUDA Graph、バッチ不変性を使ったRL rolloutの測定結果を掲載。

## 著者の主張

- 記事によると、40層のうちQwen Sparse Attention（QSA）10層がNVFP4 KVキャッシュを保持し、Gated DeltaNet 30層は固定サイズ状態を保持する。NVIDIA向け起動例では`--kv-cache-dtype nvfp4`と`--attention-config.indexer_kv_dtype fp8`を指定する。著者らはB300でFP8チェックポイントを使った性能値として、同時リクエスト1件で514 tokens/s、4件で1リクエストあたり336 tokens/sを報告している。

## 裏取り・注意点

- 記事本文に層数、キャッシュ形式、起動コマンド、測定条件が記載されている。性能値は著者らの報告として扱い、独立実測とは区別する。GPU、チェックポイント、サンプリング設定、同時リクエスト数などが異なる環境で同じ性能になることは確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM Team and Inferact, “Qwen4-35B-A3B on vLLM: Day-0 Support” (2026-12-04).

## 変更履歴

- 2026-12-28: 初回登録
