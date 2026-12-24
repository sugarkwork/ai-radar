---
name: "Swift 1.5 Qwen3.8-27B Uncensored, ATX AI3"
genre: "coding-agent"
url: "https://huggingface.co/jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI3"
model: "jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI3"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ページは小容量GPU向けファイルの実行にllamAmpere 0.7が必要で、当該版は「coming, not yet released」と記載。ページ記載のベンチマーク・VRAM値・品質比較は配布者の報告であり、独立検証ではない。"
downloads: 5621
likes: 9
created: "2026-11-17"
updated: "2026-11-17"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123039897711763604"]
fetched_at: "2026-12-24T05:13:28Z"
---

# Swift 1.5 Qwen3.8-27B Uncensored, ATX AI3

## 出来ること

- 配布者は、Qwen3.8-27B Swift 1.5を圧縮したGGUFモデルで、12GB GPU上で長いコンテキストとMTP speculative decodingを使えると説明している。

## 目的・背景

- 配布者の説明では、12GB GPUに収めつつ262,144トークンのコンテキストとMTPを利用することを狙ったモデル。ページ掲載の性能・品質比較は配布者による評価値で、独立検証ではない。

## 収録ファイル

- モデルファイル `qwen3.8-27b-Swift1.5-Uncensored-ATX-AI3.gguf` と、LSA index mapのサイドカー `lsa-qwen38-27b-d2048.gguf`。配布者は両ファイルを同じフォルダーに置くよう案内している。

## 実行条件

- ページ記載ではllamAmpere 0.7が必要。ページ上では同版を「coming, not yet released」としている。配布者が示す12GB向け条件はコンテキスト262,144、MTP有効、ピークVRAM 11,544 MiB（配布者計測）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者記載のコマンド: `./llama-server -m qwen3.8-27b-Swift1.5-Uncensored-ATX-AI3.gguf --preset 12dense`。サイドカーをモデルと同じフォルダーに置く。コマンドはllamAmpere 0.7の提供後に動作するとページに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
