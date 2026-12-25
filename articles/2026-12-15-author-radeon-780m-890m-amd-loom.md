---
name: "Radeon 780M／890M向けAMD Loomプログラムの作成と性能比較"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yljhd5/made_some_speedy_qwen4_35b_and_inkling_2_mini/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "速度・動作条件は投稿者と配布ページの報告に基づく。比較値は同一条件での独立実測ではない。配布ページの比較は両エンジンで投機的デコードを使用し、ドラフト深度も異なる。投稿の「GPUに27GB」は配布ページの現行手順と一致せず、配布ページではGTTを24GiBに設定し、Loomのメモリ上限を25GBと記載している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133185375564607997"]
fetched_at: "2026-12-25T21:00:41.617133+00:00"
---

# Radeon 780M／890M向けAMD Loomプログラムの作成と性能比較

## テーマ

- 作者がAMD Loom用のInkling 2 MiniプログラムをRadeon 780Mと890M向けに用意し、llama.cppとの性能比較や起動手順へのリンクを共有した投稿。

## 著者の主張

- 作者は32GB RAMのノートPCでQ4モデルを動かすため、ttmを27GBに設定したと説明し、測定した指標ではllama.cppよりデコードが約2倍、prefillが最大約7倍速かったと報告している。また、890M向けと780M向けのプログラムは相互に変更なしで動作したと述べている。これらは投稿者の報告。

## 裏取り・注意点

- 作者の配布ページには32GB機向けのQuick start、Linux上のGTT設定、メモリ上限、比較表がある。ページ記載の測定では、780Mの短いプロンプトでのdecodeはLoom 28.2 tok/s、llama.cpp 12.1 tok/s、8k文書のprefillは725 tok/sと181 tok/s。890Mではそれぞれ27.2対10.0 tok/s、812対184 tok/s。比較は同一GGUF・プロンプト、各3セッションの中央値とされるが、単一の独立再測定ではない。両者で投機的デコードのドラフト深度が異なり、780Mのllama.cpp 4ストリーム測定はGPUクラッシュのため未実施。投稿の27GB設定と配布ページの24GiB GTT／25GB Loomメモリ上限は別の設定値として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（作者の投稿）：https://www.reddit.com/r/LocalLLaMA/comments/1yljhd5/made_some_speedy_qwen4_35b_and_inkling_2_mini/
作者のInkling 2 Mini配布ページ・手順・比較データ：https://huggingface.co/loom-fun/Inkling-2-Mini-Loom-780M-890M

## 変更履歴

- 2026-12-25: 初回登録
