---
name: "Qwen4-35B-A3B-Unbound v2.0 (GGUF)"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF"
model: "nokeepai/Qwen4-35B-A3B-Unbound-GGUF"
license: "apache-2.0"
downloads: 2825337
likes: 829
created: "2026-12-05"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "投稿にある意図しない中国語混入率とツール呼び出し率の評価値について、対象モデル版、評価データ、測定条件をこの配布ページで確認できなかった。開発元による評価値としての投稿者の記載であり、独立検証済みの結果ではない。実用上の性能と再現性は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2135139779385905411"]
fetched_at: "2026-12-22T01:41:40.676757+00:00"
---

# Qwen4-35B-A3B-Unbound v2.0 (GGUF)

## 出来ること

- Qwen4-35B-A3Bを基にしたGGUF形式のモデル。配布元は20種の量子化ファイル（通常版13種、Paired版7種）、MTP、vision mmproj、PLE engramsを掲載している。画像入力などを含む機能の利用可否は選ぶファイルと対応ランタイムに依存する。

## 目的・背景

- 配布元はv2.0の新しいimportance matrixで量子化したと説明している。投稿者は中国語の意図しない混入率とツール呼び出し率の改善値を開発元の評価として紹介しているが、当該値の評価条件や独立検証は確認できていない。

## 収録ファイル

- GGUF量子化ファイル（Q8_0からIQ2_Mまで。通常版・Paired版）、MTP、vision mmproj、imatrix、PLE engramsなど。各ファイルのサイズや構成はモデルカードを参照。

## 実行条件

- モデルカードのQuickstartはllama.cppを使用し、Q4_K_Mの例ではGPU 24 GBとCPUへのPLEオフロードを推奨として掲載。必要メモリは量子化、コンテキスト長、キャッシュ等で変わる。実行環境での動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`hf download nokeepai/Qwen4-35B-A3B-Unbound-GGUF --revision v2.0 --include "Q4_K_M/*.gguf" --local-dir ./unbound-gguf` でファイルを取得し、`llama-server -m ./unbound-gguf/Q4_K_M/Qwen4-35B-A3B-Unbound-Q4_K_M-00001-of-00002.gguf -ot per_layer_token_embd=CPU --jinja --ctx-size 16384 --temp 0.7 --top-p 0.95 --top-k 20 --repeat-penalty 1.0 --host 127.0.0.1 --port 8080` で起動する。これは配布元掲載の手順であり、実機での再現確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
