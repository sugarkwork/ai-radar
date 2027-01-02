---
name: "Ling-3.2-air GGUF"
genre: "other"
url: "https://huggingface.co/Xylolabs/Ling-3.2-air-GGUF"
model: "Xylolabs/Ling-3.2-air-GGUF"
license: "mit"
downloads: 58811
likes: 1
created: "2026-11-24"
updated: "2027-01-01"
flags: ["unverified"]
risk_notes: "量子化の精度値は配布者が示したWikiText-2・held-out textでの評価で、独立検証ではありません。ハードウェア適合表も配布者の案内です。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136637527717020135"]
fetched_at: "2027-01-02T00:27:09Z"
---

# Ling-3.2-air GGUF

## 出来ること

- inclusionAI/Ling-3.2-airをllama.cpp向けに量子化したGGUFを配布しています。モデルカードにはテキスト用の複数量子化と、画像入力用のmmprojファイルが記載されています。

## 目的・背景

- 大規模モデルを量子化別に配布し、CUDA、Metal、CPU環境でllama.cppから利用するためのモデルカードです。

## 収録ファイル

- Q2_K、Q3_K_M、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_M、Q6_K、Q8_0のGGUF量子化を掲載。画像入力用にmmproj-Ling-3.2-air-Q8_0.ggufとmmproj-Ling-3.2-air-F16.gguf、量子化用importance matrixも記載されています。カードの表ではQ5_K_MのテキストGGUF合計サイズを97.59 GBとしています。

## 実行条件

- モデルカードはllama.cpp b11156以降を必要条件として示しています。Q5_K_Mについて128 GB unified memory構成を掲載し、KV cacheとバッファ用の追加メモリが必要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の例: `llama-server -hf Xylolabs/Ling-3.2-air-GGUF:Q4_K_M --no-mmproj --jinja -ngl 99 -c 32768 -np 1`。分割量子化ファイルを使う場合はpart 1から開始するよう案内されています。

## 変更履歴

- 2027-01-02: 初回登録
