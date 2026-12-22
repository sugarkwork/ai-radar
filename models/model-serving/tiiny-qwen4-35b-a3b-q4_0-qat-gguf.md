---
name: "Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF"
model: "Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF"
license: "apache-2.0"
downloads: 5227
likes: 12
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "QATによる精度改善などの評価値は配布者のモデルカード記載であり、独立検証は未確認。記載されたllama.cppの利用手順も実用・再現性は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134259012874932304"]
fetched_at: "2026-12-21T21:20:00Z"
---

# Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF

## 出来ること

- 配布者の説明では、Qwen4-35B-A3BをベースにQATを行ったPure-Q4_0のGGUFモデル。モデルカードには、llama.cppでHugging Faceから直接起動する例 `llama-server -hf Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF -ngl 999 -c 32768 --jinja` が掲載されている。これは配布者記載の手順で、実用・再現性は未確認。

## 目的・背景

- 配布者は、BF16 QATチェックポイントをPure-Q4_0量子化向けに学習し、量子化後の性能低下を抑える意図を説明している。MMLU-Proの評価値や出力長の比較もモデルカードに記載されているが、ここでは配布者の報告として扱い、独立実測とはみなさない。

## 収録ファイル

- モデルカード記載: `Qwen4-35B-A3B-Q4_0-QAT-Pure-Q4_0.gguf` (39.42 GiB)、画像入力用 `mmproj-Qwen4-35B-A3B-Q4_0-QAT-Q8_0.gguf` (586 MiB)。配布者によれば、主要な線形・attention・MoE expert・lm_headテンソルはQ4_0で、token embeddingとPLE n-gramテーブルはQ8_0など。

## 実行条件

- モデルカードは、llama.cppでのHugging Face直接起動例を掲載し、20BのPLE n-gramテーブルは既定の `--lazy-mode auto` でディスクから遅延読込されると説明している。モデルカード記載のVRAM目安は約19 GiB。実際の必要メモリや環境別の動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `llama-server -hf Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF -ngl 999 -c 32768 --jinja`。ローカルファイルを使う場合は `-m Qwen4-35B-A3B-Q4_0-QAT-Pure-Q4_0.gguf` を指定し、画像入力時は `--mmproj mmproj-Qwen4-35B-A3B-Q4_0-QAT-Q8_0.gguf` を追加する例も記載。いずれも配布者記載の手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
