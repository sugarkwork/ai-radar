---
name: "Ling-3.1-flash-1019 GGUF（bartowski量子化）"
genre: "model-serving"
url: "https://huggingface.co/bartowski/Ling-3.1-flash-1019-GGUF"
model: "bartowski/Ling-3.1-flash-1019-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "Q4_K_Mは配布ページ記載で357.97GB、複数パートです。必要なメモリ・ストレージ量や対象環境での動作・性能は個別に確認してください。配布ページ記載の手順と品質評価は配布者の説明であり、独立検証ではありません。"
downloads: 28958
likes: 1
created: "2026-10-28"
updated: "2026-10-28"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:15:30Z"
---

# Ling-3.1-flash-1019 GGUF（bartowski量子化）

## 出来ること

- Ling-3.1-flash-1019を元モデルとするGGUF量子化を取得し、配布ページ記載の手順でllama.cpp、vLLM、Ollamaなどから利用できます。Q4_K_Mは357.97GBと記載されています。

## 目的・背景

- 元投稿はLing系のローカルモデル候補としてこの配布物を挙げています。配布ページはinclusionAI/Ling-3.1-flash-1019を元モデルとして記載しています。

## 収録ファイル

- 配布ページにはQ8_0からIQ2_XXSまで複数の量子化形式が掲載され、Q4_K_MなどSplit欄がtrueの形式は複数パートで保存されると説明されています。

## 実行条件

- 配布者はllama.cpp release b11913で量子化したと記載し、新たに対応したアーキテクチャの場合はb11913以降が必要になることがあるとしています。Q4_K_Mの掲載サイズは357.97GBです。具体的な必要RAM/VRAMは確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ掲載のHugging Face CLI手順は、`pip install -U "huggingface_hub[cli]"` の後に `hf download bartowski/Ling-3.1-flash-1019-GGUF --include "Ling-3.1-flash-1019-Q4_K_M/*" --local-dir ./` を実行して取得するものです。llama.cppの起動例は `llama-server -hf bartowski/Ling-3.1-flash-1019-GGUF:Q4_K_M` です。手順は配布ページの記載で、実行結果は独立確認していません。

## 変更履歴

- 2026-12-19: 初回登録
