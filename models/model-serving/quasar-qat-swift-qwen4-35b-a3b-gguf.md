---
name: "Swift-Qwen4-35B-A3B-GGUF (QUASAR-QAT)"
genre: "model-serving"
url: "https://huggingface.co/QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF"
model: "QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 8501
likes: 30
created: "2026-12-13"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "評価値と速度は配布者が記載した測定結果で、独立した再現は確認できていない。個別の環境での実用性・再現性は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/LOREbeginning/status/2132262343585526116"]
fetched_at: "2026-12-15T06:52:31.531796+00:00"
---

# Swift-Qwen4-35B-A3B-GGUF (QUASAR-QAT)

## 出来ること

- Swift-Qwen4-35B-A3Bを基にした、QUASAR-QATによるGGUF量子化モデル。モデルカードでは1-bitから8-bitまで12種類の量子化を案内し、Vision用mmprojとMTPドラフトヘッドについても記載している。配布者の評価では、Q4_K_M（21.54 GB）はAIME 2025 avg@4で79.2%、GPQA-Diamondで81.3%、HumanEval+で90.2%。これらは配布者による評価値であり、独立検証済みの性能ではない。

## 目的・背景

- 配布者は、Swift-Qwen4-35B-A3Bの量子化版として公開し、各量子化段階のサイズや評価値、同サイズ帯の他の公開GGUFとの比較を提示している。量子化による性能や出力品質の優位性は配布者の評価・主張として扱う。

## 収録ファイル

- モデルカード記載では、GGUF量子化はIQ1_S（9.74 GB）からQ8_0（38.61 GB）まで12段階。量子化ファイルは複数パートに分割される。Vision用mmprojはBF16（903 MB）とQ8_0（614 MB）、SSDに置くn-gram PLEテーブルも案内されている。

## 実行条件

- モデルカードには、llama.cpp、Ollama、LM Studioなどでの利用方法が記載されている。必要なGPUメモリや速度は量子化段階、実行環境、設定に依存する。カード上の「Fits」やベンチマーク値は配布者の記載であり、個別環境での動作を保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppのモデルカード記載例：`llama-server -hf QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF:Q4_K_M -ngl 99 --jinja --spec-type draft-mtp --spec-draft-n-max 3`。Ollamaでは `ollama run hf.co/QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF:Q4_K_M`。量子化名は利用するティアに合わせて置き換える。ここに記載した手順はモデルカードに掲載されたもので、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
