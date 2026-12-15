---
name: "DeepSeek V4.1 Flash 1017 Uncensored GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF"
model: "AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF"
license: "mit"
downloads: 239415
likes: 744
created: "2026-10-28"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "記載されたベンチマーク、単一12 GB GPUでの実行条件、実用性は独立検証していない。実行にはモデル本体のほか、配布者が案内する約110 GBの共有Engramファイルが必要。元投稿の「完全無料・カード不要」は別サービスについての主張で、このモデルの配布ページからは確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:06:15.608703+00:00"
---

# DeepSeek V4.1 Flash 1017 Uncensored GSQ-RCO GGUF

## 出来ること

- 配布者の説明では、DeepSeek V4.1 Flash 1017を基にしたGGUF量子化モデルで、元モデルの拒否応答を減らす編集が施されている。配布者は変更箇所をattention output、shared-expert FFN-down、Engram valueの各テンソルと説明し、routed-expert層は元の量子化状態のまま保持したとしている。llama.cpp、vLLM、Ollamaなどでの利用例も掲載されている。

## 目的・背景

- 配布者は、元モデルが拒否するリクエストにも応答するよう調整したモデルとして公開している。拒否を話題ごとに限定して残す編集ではないと説明している。

## 収録ファイル

- 配布ページではIQ1_M、IQ2_XXS、IQ2_XSなどのGGUF量子化版を案内している。Strataで動かす手順には、別配布元のISTA-DASLab共有Engramファイル（配布者記載で約110 GB）も必要。

## 実行条件

- 配布者はStrataを使った実行例を掲載し、モデルのバックボーンをシステムメモリに置き、EngramテーブルをSSDから読み込む構成を説明している。単一12 GB GPUで動くとの記載もあるが、配布者の報告であり、独立した実行確認ではない。IQ2_XXSの手順ではモデルの複数シャードと共有Engramファイルの保存容量が必要となる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ記載のStrata利用例：`hf download AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF --include "*IQ2_XXS*" --local-dir ds-unc`、続けて `hf download ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF --include "*Engram*" --local-dir ds-unc` で共有Engramファイルを取得し、`strata launch --model-path ds-unc/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-IQ2_XXS-00001-of-00004.gguf` を実行する。ページにはllama.cpp、vLLM、Ollama等の手順もある。これらは掲載手順であり、ここでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
