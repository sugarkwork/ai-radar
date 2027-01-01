---
name: "Dory2.0-4B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/ai-laboratories/Dory2.0-4B-GGUF"
model: "ai-laboratories/Dory2.0-4B-GGUF"
license: "openmdw-1.1"
flags: ["unverified"]
risk_notes: "投稿の「8GB」区分は個々の実行環境での必要VRAMを保証しない。配布ページのRTX 3060測定はQ4_K_M、65,536入力トークン、8-bit KV cache、2ループ等の条件付き報告で、別環境の性能は未確認。"
downloads: 11500
likes: 1
created: "2026-12-24"
updated: "2026-12-25"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2138838189263421840"]
fetched_at: "2027-01-01T19:47:01Z"
---

# Dory2.0-4B-GGUF

## 出来ること

- 4Bパラメータのループ型テキスト生成モデル。推論時に共有リカレントブロックのループ回数を1〜4回に設定できる。NVIDIAはループ回数に応じたベンチマーク結果を公表している。

## 目的・背景

- NVIDIA Nemotron Labsが公開したDory2.0のGGUF量子化配布物。配布者の説明ではNVIDIAのBF16 GGUFから変換したQ4_K_MとQ8_0を収録し、ベースモデルの重みを変更するファインチューニングは行っていない。

## 収録ファイル

- Dory2.0-4B-Q4_K_M.gguf（2.69 GB）とDory2.0-4B-Q8_0.gguf（4.39 GB）。

## 実行条件

- 配布ページにはllama.cpp、vLLM、Ollama等での利用例がある。Dory2.0対応の実装が必要で、llama.cpp利用例は対応コードを含む版を前提とする。モデルは最大256Kコンテキスト、ループ数1〜4に対応。

対応言語: 配布ページおよびNVIDIAモデルカードで確認できる対象は英語とコード。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cpp利用例：`llama serve -hf ai-laboratories/Dory2.0-4B-GGUF:Q4_K_M` または `llama cli -hf ai-laboratories/Dory2.0-4B-GGUF:Q4_K_M`。配布ページにはvLLMとOllamaの起動例も掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
