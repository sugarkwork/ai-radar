---
name: "FahadPrimeX-HexaQwen4-28B-A3B-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-GGUF"
model: "mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-GGUF"
license: "apache-2.0"
downloads: 4659
likes: 2
created: "2026-12-11"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿の「再学習なし」は作者ページの説明と一致しない。作者はRidge refit後にCoding-RL、Router調整、教師KL蒸留を行ったと記載している。ベンチマーク値は作者報告で、独立検証ではない。Q4_K_Mの配布ページ記載サイズは31.8 GB。作者ページには29.09 GiBとある。32 GB以上での利用を一律に保証する根拠や、実環境での必要メモリ量は確認できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131404389004747180"]
fetched_at: "2026-12-27T16:05:01Z"
---

# FahadPrimeX-HexaQwen4-28B-A3B-GGUF

## 出来ること

- Qwen4系を基にしたGGUFモデルをローカル推論に利用できる。配布ページにはllama.cpp、Ollama、Docker Model Runnerなどの起動例がある。

## 目的・背景

- 配布者はこのモデルをFahadPrimeX公開モデルのstatic quantと説明している。元モデル作者はQwen4-35B-A3Bから専門家を削減し、Ridge refitを行った後、Coding-RL、Router調整、教師KL蒸留も実施したと説明している。

## 収録ファイル

- 配布ページにはQ2_KからQ8_0までの量子化ファイルが掲載されている。Q4_K_Mは配布ページで31.8 GB、作者のGGUF案内では29.09 GiBと記載されている。

## 実行条件

- 配布ページにはllama.cppでQ4_K_Mを指定する起動例がある。作者のGGUF案内はQ4_K_Mを29.09 GiBとしている。実際の必要メモリは実行環境や設定によって異なり、個別には未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例: `llama serve -hf mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-GGUF:Q4_K_M`。Ollamaでは `ollama run hf.co/mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-GGUF:Q4_K_M` の例も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
