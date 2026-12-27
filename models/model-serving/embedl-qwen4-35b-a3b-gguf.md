---
name: "Qwen4-35B-A3B GGUF by Embedl"
genre: "model-serving"
url: "https://huggingface.co/embedl/Qwen4-35B-A3B-GGUF"
model: "embedl/Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルファイルはHugging Faceでゲートされており、アクセス時にログインまたは登録と条件確認が必要。H200の速度値はレビュー中のllama.cpp CUDA変更を含むため、標準ビルドでの結果と区別が必要。速度・品質の数値は配布者記載の評価で、独立検証ではない。"
downloads: 60790
likes: 5
created: "2026-12-09"
updated: "2026-12-10"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131527466376183893"]
fetched_at: "2026-12-27T15:05:47Z"
---

# Qwen4-35B-A3B GGUF by Embedl

## 出来ること

- Qwen4-35B-A3Bを4-bit Q4_K_XLまたは5-bit Q5_K_XLのGGUFとして利用できる。BF16 logitsとのKLD・top-1一致率や、A40/H200でのdecode速度をモデルカードが比較している。配布者の説明では、MTPを保持したllama.cppで利用でき、vision projectorも同じリポジトリに含まれる。

## 目的・背景

- 配布者は、同じbit幅で最もダウンロードされた参照GGUFと比べ、BF16モデルへの近さとdecode速度を改善したファイルとして紹介している。比較値は配布者が記載した評価結果であり、独立測定として確認したものではない。

## 収録ファイル

- Q4_K_XL GGUF（36.17 GB）、Q5_K_XL GGUF（41.95 GB）、vision projectorのmmproj-BF16.gguf（0.90 GB）。

## 実行条件

- モデルカードの例ではllama.cppでコンテキスト長8192、flash attention有効、MTPのdraft上限2を指定する。カードにはmacOS/Linux、Windows、Docker、vLLM、Ollama等から使う例がある。GGUF本体はゲート対象で、ログインまたは登録後に条件を確認してアクセスする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例：`hf download embedl/Qwen4-35B-A3B-GGUF Qwen4-35B-A3B-Embedl-Q4_K_XL.gguf mmproj-BF16.gguf --local-dir .` の後、`llama-server -m Qwen4-35B-A3B-Embedl-Q4_K_XL.gguf --mmproj mmproj-BF16.gguf -ngl 999 -fa on --jinja -c 8192 -ot per_layer_token_embd=CPU --spec-type draft-mtp --spec-draft-n-max 2` を実行する。5-bit版ではモデルファイル名をQ5_K_XLのものに置き換える。

## 変更履歴

- 2026-12-27: 初回登録
