---
name: "QUASAR-QAT/Qwen4-35B-A3B-GGUF"
genre: "other"
url: "https://huggingface.co/QUASAR-QAT/Qwen4-35B-A3B-GGUF"
model: "QUASAR-QAT/Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 427908
likes: 143
created: "2026-12-11"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿文の「全8サイズ」は配布ページの「Pick a file」にある12種類と一致しない。速度・品質ベンチマークは配布者が記載した評価結果であり、独立検証は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132068868466082073"]
fetched_at: "2026-12-27T00:55:40Z"
---

# QUASAR-QAT/Qwen4-35B-A3B-GGUF

## 出来ること

- Qwen4-35B-A3Bを基にしたGGUF量子化モデルの配布ページ。量子化ファイル、ファイルサイズ、ベンチマーク表、llama.cpp・vLLM・Ollamaなどでの利用例を掲載している。

## 目的・背景

- 配布者は量子化ごとのファイル情報や評価結果を掲載している。評価値は配布者のページ上の報告として扱う。

## 収録ファイル

- 「Pick a file」にはIQ1_S、IQ2_XXS、IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S、Q3_K_XL、Q4_K_M、Q4_K_XL、Q5_K_M、Q6_K、Q8_0の12種類が掲載されている。ページは画像入力用mmprojとPLE n-gramテーブルにも言及している。

## 実行条件

- ページにはmacOS・Linux向けインストール例、WindowsのWinGet例、Docker例、vLLMやOllamaでの起動例がある。ファイルサイズや掲載された適合ハードウェア目安は量子化ごとに異なる。ベンチマーク値はページ記載の測定条件に基づく配布者の報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページ掲載のllama.cpp例では、`llama serve -hf QUASAR-QAT/Qwen4-35B-A3B-GGUF:Q4_K_M` でサーバーを起動し、`llama cli -hf QUASAR-QAT/Qwen4-35B-A3B-GGUF:Q4_K_M` で端末から推論する。

## 変更履歴

- 2026-12-27: 初回登録
