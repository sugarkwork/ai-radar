---
name: "Swift Qwen4-35B-A3B GGUF"
genre: "coding-agent"
url: "https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF"
model: "ukisai/Swift-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 1832107
likes: 400
created: "2026-12-10"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者が公開した評価結果で、独立した再測定ではない。Terminal-Bench 2.1とDeepSWE v1.1では、配布者はローカル利用を想定したトークン上限で比較したと説明している。実際の性能は量子化、実行環境、設定に依存する。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mingzi206/status/2132458366547145066"]
fetched_at: "2026-12-26T16:50:17Z"
---

# Swift Qwen4-35B-A3B GGUF

## 出来ること

- Qwen4-35B-A3B派生モデルのGGUF量子化版をローカル推論に利用できる。配布者は、Terminal-Bench 2.1で思考トークン中央値54.2%減、LiveCodeBenchで平均トークン数40.5%減とスコア上昇を報告している。

## 目的・背景

- 配布者によると、長くなりがちな推論を抑えつつ、コーディングやエージェント系タスクの性能を保つことを狙った派生モデル。学習方法として、過剰な思考に結び付く高エントロピーのトークンを抑制し、注意層ではベースモデルのKLを保つ方法を説明している。

## 収録ファイル

- 複数のGGUF量子化ファイルを収録。モデル重みとレイヤー別n-gram埋め込みテーブルは2ファイルに分割されている。BF16のvision projector（mmproj-BF16.gguf）と、llama-serverのPLE向けengramテーブルも案内されている。

## 実行条件

- ページではllama.cpp、Ollama、Docker Model Runnerなどからの利用例を掲載。必要メモリは量子化形式やコンテキスト長で変わる。掲載例ではQ4_K_Mを利用し、別のモデルカードではGPUメモリに合わせて並列数とコンテキスト長を調整するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例：`llama serve -hf ukisai/Swift-Qwen4-35B-A3B-GGUF:Q4_K_M`。Ollamaの例：`ollama run hf.co/ukisai/Swift-Qwen4-35B-A3B-GGUF:Q4_K_M`。画像入力には配布ページ記載のvision projectorが必要。

## 変更履歴

- 2026-12-26: 初回登録
