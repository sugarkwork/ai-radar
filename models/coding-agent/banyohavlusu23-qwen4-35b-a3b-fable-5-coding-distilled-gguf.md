---
name: "Qwen4-35B-A3B Fable-5 Coding Distill (GGUF)"
genre: "coding-agent"
url: "https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF"
model: "banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF"
license: "apache-2.0"
downloads: 77815
likes: 224
created: "2026-12-08"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "学習データ・蒸留内容・能力向上の主張、および推奨ハードウェア構成は配布者の記述で、独立した再現確認はない。カード本文は35B totalと説明する一方、Hugging Faceのモデル情報欄は36B paramsと表示しており、パラメータ数の表示に差がある。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/HeLi8866/status/2132144611489706061"]
fetched_at: "2026-12-15T06:54:10.898918+00:00"
---

# Qwen4-35B-A3B Fable-5 Coding Distill (GGUF)

## 出来ること

- 配布者は、Qwen4-35B-A3BをFable 5のコーディング・デバッグ軌跡でファインチューニングしたGGUFモデルと説明している。GGUFはQ8_0からIQ2_XXSまで7種類。llama.cppの`--ple`対応ビルドで動かす手順が掲載され、OpenAI互換サーバー経由でコーディングエージェント等から使う設定例もある。能力や品質の向上は配布者の説明で、独立評価は確認していない。

## 目的・背景

- ローカル環境でコーディング・デバッグ向けのモデルを使うための配布物。配布者によれば、Qwen4-35B-A3BをFable 5のコーディング・デバッグ軌跡400件で1 epoch学習した。学習・蒸留の内容や効果は配布者の報告である。

## 収録ファイル

- モデルカード記載のGGUF量子化ファイルはQ8_0（39.6 GB）、Q6_K（30.5 GB）、Q4_K_M（22.0 GB）、IQ4_XS（19.7 GB）、Q3_K_M（17.4 GB）、IQ2_XS（14.7 GB）、IQ2_XXS（13.7 GB）。BF16 LoRAアダプターも掲載。GGUF本体だけでは起動できず、別配布のEngram/PLEファイルを`--ple`で指定する必要がある。カードはQ8_0のPLEを推奨（21.8 GB）、小さいIQ4_NL（11.5 GB）も案内している。

## 実行条件

- モデルカードはQwen4および`--ple`に対応するllama.cppビルドを要求している。PLEファイルはシステムRAMに置く設定例（`-ot per_layer_token_embd=CPU`）があり、カード記載の必要量はQ8_0で21.8 GB、IQ4_NLで11.5 GB。VRAM別の量子化選択やCPUへのMoEオフロード設定も示されているが、実環境での動作・性能は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、まずモデルとPLEファイルを取得する。例：`hf download banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf --local-dir .`、`hf download banyohavlusu23/Qwen4-35B-A3B-PLE-Q8_0-GGUF Qwen4-35B-A3B-PLE-Q8_0.gguf --local-dir .`。次に`llama-server -m Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf --ple Qwen4-35B-A3B-PLE-Q8_0.gguf -ot per_layer_token_embd=CPU -c 65536 -ngl 999 --jinja --cache-type-k q8_0 --cache-type-v q8_0 --host 127.0.0.1 --port 8091`でサーバーを起動する例がある。コマンドは配布元のモデルカード記載手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
