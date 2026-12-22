---
name: "Qwen3.5-9B"
genre: "model-serving"
url: "https://huggingface.co/Qwen/Qwen3.5-9B"
flags: ["unverified"]
risk_notes: "性能値は作者報告であり、独立実測ではない。MMFlashのドラフトモデルとの組み合わせの互換性は、このモデルカードでは確認できない。"
model: "Qwen/Qwen3.5-9B"
downloads: 3135737
likes: 2574
created: "2026-02-27"
updated: "2026-03-02"
license: "apache-2.0"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:13:20Z"
---

# Qwen3.5-9B

## 出来ること

- 画像とテキストを入力して文章を生成する9Bモデル。公式カードには推論、コード生成、画像理解、ツール呼び出し向けの評価や利用例がある。

## 目的・背景

- Qwenが公開した事後学習済みモデル。視覚エンコーダーを備え、Gated DeltaNetとAttentionを組み合わせる。公式カードでは標準コンテキスト長を262,144トークンと説明している。

## 収録ファイル

- Hugging Face Transformers形式のモデル重みと設定ファイル。ライセンスはApache-2.0。

## 実行条件

- 公式カードはTransformers、vLLM、SGLang、KTransformersを案内している。対応版の推論環境が必要。長いコンテキストでメモリ不足になる場合は上限を下げる。必要なGPUメモリ量は設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- vLLM対応環境を用意し、`vllm serve Qwen/Qwen3.5-9B --port 8000 --tensor-parallel-size 1 --max-model-len 262144 --reasoning-parser qwen3` で起動する。OpenAI互換の `/v1` に接続し、Chat Completions APIでモデル名を指定する。ツール呼び出しには公式例で `--enable-auto-tool-choice --tool-call-parser qwen3_coder` を追加している。

## 変更履歴

- 2026-12-22: 初回登録
