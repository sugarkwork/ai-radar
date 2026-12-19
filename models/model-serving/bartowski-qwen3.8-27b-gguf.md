---
name: "bartowski/Qwen3.8-27B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/bartowski/Qwen3.8-27B-GGUF"
model: "bartowski/Qwen3.8-27B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカード記載の機能・量子化比較は配布者の説明・測定報告であり、独立した実機検証ではない。必要メモリや利用環境での速度・品質は確認していない。投稿の「256K」文脈長は対象リポジトリのモデルカードで確認できず、ここでは確定情報として扱わない。"
downloads: 285585
likes: 248
created: "2026-08-14"
updated: "2026-10-13"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:09:04Z"
---

# bartowski/Qwen3.8-27B-GGUF

## 出来ること

- Qwen3.8-27BのGGUF量子化モデルをローカルで利用できる。モデルカードはllama.cppでのテキスト利用と、mmprojファイルを組み合わせた画像入力に対応すると説明している。

## 目的・背景

- 投稿者はローカル保存して利用できるモデルの配布先として本リポジトリを紹介している。配布者のモデルカードでは、元モデルをQwen/Qwen3.8-27Bとし、llama.cpp b10896を使って量子化したと記載。

## 収録ファイル

- 複数のGGUF量子化ファイルと画像入力用のmmproj-Qwen3.8-27B-f16.gguf、mmproj-Qwen3.8-27B-bf16.ggufを掲載。モデルカード記載ではQ4_K_Mは17.44GB。

## 実行条件

- 配布者はllama.cppを実行環境として案内し、モデルのアーキテクチャ対応に必要な場合はllama.cpp b10896以降を使用するよう記載。量子化ファイルは同カードの説明上、llama.cpp b10896で作成。実際に必要なメモリ・性能は環境により異なり未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の取得例: `pip install -U "huggingface_hub[cli]"` の後、`hf download bartowski/Qwen3.8-27B-GGUF --include "Qwen3.8-27B-Q4_K_M.gguf" --local-dir ./`。起動例は `llama-server -hf bartowski/Qwen3.8-27B-GGUF:Q4_K_M`。カードはllama.cppに加えてLM Studio、koboldcpp、ramalama、Jan AI、Text Generation Web UI、LoLLMs、Atomic Chatでも利用可能と案内。画像ファイルを手動で読み込む場合は `--mmproj` を指定し、`-hf` 使用時はllama.cppがmmprojを自動取得すると記載。

## 変更履歴

- 2026-12-19: 初回登録
