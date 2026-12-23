---
name: "Mistral 5 Nano 95B A7B Unbound GGUF"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF"
model: "nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF"
license: "other"
downloads: 0
likes: 14
created: "2026-12-20"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "投稿のベンチマーク値は、対象GGUFページ内の配布者記載値と一部一致しない。GGUFページではGPQA-Diamond 86.36%、MMLU 86.33%、HumanEval 94.51%、明示的拒否率0.2%と記載され、投稿の91.3%、88.4%、98.2%、0.0%とは異なる。測定条件や値の適用対象を確定できないため、投稿値をこのGGUFの確定性能として扱わない。実用性能は独立検証していない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135539793358663871"]
fetched_at: "2026-12-23T07:10:34.042797+00:00"
---

# Mistral 5 Nano 95B A7B Unbound GGUF

## 出来ること

- Mistral 5 Nanoを基にした95B級・6.7B activeのMoEモデルを、GGUF形式でローカル推論に利用できる。配布ページは画像入力、MTP speculative decodingを含む構成を案内し、llama.cpp、LM Studio、Ollamaなどでの利用手順を掲載している。ベンチマーク値や拒否率は配布者の報告であり、独立評価ではない。

## 目的・背景

- nokeep labsによるMistral 5 NanoのUnbound派生モデル。配布者は、元モデルの重みを基にしたGGUF量子化と、視覚機能・MTPを含む配布構成を説明している。

## 収録ファイル

- 配布ページにはMXFP4_MOE、複数の量子化GGUF、vision projector、MTP関連ファイルなどが案内されている。分割ファイル構成では、両方のshardを同じディレクトリに置くよう記載されている。

## 実行条件

- 配布者のQuick Startでは、記載のllama.cpp手順にPR #35028および#35052を含むビルド（masterのf8437be以降）が必要。Basalt版ではなく、このGGUF配布物についての条件。単一32 GB GPU向けに27.28 GiBのIQ2_XXSファイルを使う案内もある。実際の必要メモリは量子化、コンテキスト長、実行構成に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者掲載のllama.cpp例では、MXFP4_MOEの先頭shard、mmproj-BF16.gguf、MTPファイルを指定してllama-serverを起動する。例の主な設定は--jinja、--ctx-size 65536、--flash-attn on、KV cacheのq8_0指定、port 8080。ファイル名は実際に取得する配布ファイルに合わせる。

## 変更履歴

- 2026-12-23: 初回登録
