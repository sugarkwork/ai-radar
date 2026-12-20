---
name: "Hy4-preview-GGUF"
genre: "other"
url: "https://huggingface.co/AngelSlim/Hy4-preview-GGUF"
model: "AngelSlim/Hy4-preview-GGUF"
license: "Apache-2.0 (Tencentの上流README記載)"
flags: ["unverified"]
risk_notes: "モデルカード冒頭のllama.cpp簡易起動例と本文の説明に食い違いがある。本文ではstock llama.cppは非対応で、hyv4対応パッチが必要と記載されているため、本文の手順を掲載。手順と性能値は配布者の記載で、独立検証は未確認。"
downloads: 331884
likes: 103
created: "2026-08-28"
updated: "2026-11-16"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ai_hakase_/status/2122118210568773861"]
fetched_at: "2026-12-20T03:29:09Z"
---

# Hy4-preview-GGUF

## 出来ること

- 配布者は、Tencent Hy4-previewをGGUF形式に量子化したQ4_K_M、UD-IQ1_M、STQ1_0の3種を掲載している。用途としてローカル推論を案内し、Q4_K_Mを標準的な選択肢として説明している。

## 目的・背景

- Tencentの上流READMEによるとHy4 previewはMoEモデルで、総パラメータ数770B、トークンごとの活性化パラメータ数49B。ここで扱う対象はそのHy4-previewのGGUF量子化配布物。

## 収録ファイル

- モデルカード記載の主なGGUFはHy4-preview-Q4_K_M.gguf（435.20 GiB）、Hy4-preview-UD-IQ1_M.gguf（219.83 GiB）、Hy4-preview-STQ1_0.gguf（213.66 GiB）。実行用パッチ群と量子化レシピも掲載されている。

## 実行条件

- モデルカード本文ではstock llama.cppは非対応で、hyv4アーキテクチャ対応パッチが必要とされる。記載されたビルド例はllama.cppの特定コミットにパッチを適用し、CUDA 13.0とCUDAビルドを使う構成。STQ1_0用パッチはQ4_K_Mだけを使う場合は省略可能。全重みをVRAMに載せる場合の目安としてQ4_K_M約435 GiB、STQ1_0約214 GiBと配布者が記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の本文手順: llama.cppをcloneして`git checkout 0cea36222`を実行し、`hy4-preview-patch/0001-hyv4-architecture.patch`を適用する。STQ1_0も使う場合は`0002-stq1_0-quant-and-cuda.patch`も適用する。CUDA環境に合わせてビルドし、例えば`build-cuda/bin/llama-cli -m Hy4-preview-Q4_K_M.gguf -ngl 99 -c 8192 --temp 0 -n 512 --no-warmup --jinja -st -f prompt.txt`で単一プロンプトを実行する。チャットには`--jinja`が必要と配布者は説明。

## 変更履歴

- 2026-12-20: 初回登録
