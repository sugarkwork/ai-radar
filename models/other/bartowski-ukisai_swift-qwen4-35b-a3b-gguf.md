---
name: "bartowski/ukisai_Swift-Qwen4-35B-A3B-GGUF"
genre: "other"
url: "https://huggingface.co/bartowski/ukisai_Swift-Qwen4-35B-A3B-GGUF"
model: "bartowski/ukisai_Swift-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 149014
likes: 26
created: "2026-12-11"
updated: "2026-12-12"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2132356418216886605"]
fetched_at: "2026-12-26T18:55:57Z"
---

# bartowski/ukisai_Swift-Qwen4-35B-A3B-GGUF

## 出来ること

- Swift-Qwen4-35B-A3BのGGUF量子化ファイルを選んで、llama.cppなどで推論できます。配布ページには画像入力に使うmmprojファイルと、llama.cppでMTPによる投機的デコードを有効にする方法も記載されています。

## 目的・背景

- 配布ページによると、量子化ファイルはllama.cpp b13119を使って作成されています。モデルのアーキテクチャを新たにサポートした版では、同版以降が必要になる場合があります。

## 収録ファイル

- 複数の量子化形式のGGUFファイル、画像入力用のbf16/f16 mmproj、量子化レイアウト情報などを掲載。ページ上の例ではQ4_K_Mが36.13GBです。正確な一覧とサイズは配布ページを参照してください。

## 実行条件

- 配布ページはllama.cppでの実行を案内し、LM Studio、koboldcpp、ramalama、Jan AI、Text Generation Web UI、LoLLMs、Atomic Chatでも動作すると説明しています。必要なメモリ量は選ぶ量子化ファイルや実行環境で異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページ記載の例: `llama-server -hf bartowski/ukisai_Swift-Qwen4-35B-A3B-GGUF:Q4_K_M`。画像入力を手動で読み込む場合は`--mmproj`で対応するprojectorを渡します。MTPを使う場合はllama.cppのコマンドに`--spec-type draft-mtp`を加えると説明されています。

## 変更履歴

- 2026-12-26: 初回登録
