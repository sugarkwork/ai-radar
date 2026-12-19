---
name: "Qwen3.8-Flash-Next-GGUF (bartowski量子化版)"
genre: "model-serving"
url: "https://huggingface.co/bartowski/Qwen3.8-Flash-Next-GGUF"
model: "bartowski/Qwen3.8-Flash-Next-GGUF"
license: "other"
downloads: 100897
likes: 51
created: "2026-08-28"
updated: "2026-10-13"
flags: ["unverified"]
risk_notes: "Q4_K_Mは配布者のREADMEで119.60GBと記載。実行に必要なメモリ量や速度は未確認。配布ページのライセンス表記はqwen-community-1.0。利用条件はリンク先ライセンスを確認すること。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:11:19+00:00"
---

# Qwen3.8-Flash-Next-GGUF (bartowski量子化版)

## 出来ること

- Qwen3.8-Flash-NextのGGUF量子化版を配布。READMEではテキスト入力と、mmprojファイルを使う画像入力に対応すると説明している。

## 目的・背景

- 配布者READMEによると、llama.cpp b10665を使って量子化された配布物。

## 収録ファイル

- BF16および複数の量子化形式を収録。README記載のQ4_K_Mは119.60GBで、複数ファイルに分割されている。画像入力用mmprojファイルも含む。

## 実行条件

- 配布者READMEはllama.cpp b10665以降を案内し、画像入力にはmmprojファイルを使用すると説明している。llama.cppの導入例とllama-serverでの実行例を掲載。実メモリ要件や性能は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README記載の取得例：`hf download bartowski/Qwen3.8-Flash-Next-GGUF --include "Qwen3.8-Flash-Next-Q4_K_M/*" --local-dir ./`。実行例：`llama-server -hf bartowski/Qwen3.8-Flash-Next-GGUF:Q4_K_M`。手順は配布者の記載であり、こちらでは実行していない。

## 変更履歴

- 2026-12-19: 初回登録
