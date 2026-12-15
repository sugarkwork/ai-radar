---
name: "Cyber-Frost-35B-NVFP4"
genre: "model-serving"
url: "https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-NVFP4"
model: "Blackfrost-AI/Cyber-Frost-35B-NVFP4"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカード記載の性能・ベンチマーク結果は配布者による報告で、独立検証は未確認。必要なGPU・CPUメモリや実用上の性能は利用環境に依存する。"
downloads: 2110
likes: 26
created: "2026-12-04"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:43:11Z"
---

# Cyber-Frost-35B-NVFP4

## 出来ること

- Qwen4-35B-A3Bを基にしたNVFP4量子化モデル。モデルカードは画像・テキスト入力対応と説明し、vLLMでのサービング手順を掲載しています。性能や評価結果は配布者の報告です。

## 目的・背景

- 配布者は、Cyber-Frost-35BのNVFP4版として公開し、MTP重みを2026年12月7日付のQwen4更新版に差し替えたと説明しています。

## 収録ファイル

- モデルカードによると、NVFP4 W4A4（group size 16）の重みとFP8 PLEを含み、重みは11シャードです。配布者はディスクサイズを46.86 GBと記載しています。

## 実行条件

- READMEはvLLMの `vllm/vllm-openai:qwen4` コンテナを使う例を掲載し、2基のNVIDIA B300での検証を配布者の測定結果として報告しています。VRAM・CPUメモリ要件は使用GPUや設定に左右されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README掲載の例では、モデルディレクトリをコンテナ内の `/host/model` に読み取り専用でマウントし、`vllm/vllm-openai:qwen4` から起動します。コマンド全文と推奨サンプリング設定は対象の[公式README](https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-NVFP4/blob/main/README.md)を参照してください。ここでは実行確認していません。

## 変更履歴

- 2026-12-15: 初回登録
