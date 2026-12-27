---
name: "NemoChonk-Nano-95B-A7B-Preview Uncensored GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/Abiray/NemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-GGUF"
model: "Abiray/NemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-GGUF"
license: "other"
downloads: 78845
likes: 19
created: "2026-12-24"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2137172447950778609"]
fetched_at: "2026-12-27T18:03:36+00:00"
---

# NemoChonk-Nano-95B-A7B-Preview Uncensored GSQ-RCO GGUF

## 出来ること

- Mistral 5 Nano Previewを元に拒否・安全な代替回答の方向を重みから除去したと配布者が説明するGGUFモデル。IQ3_XXS（37.21 GB）とIQ2_S（34.28 GB）を配布。ページにはllama.cppのCLI推論とOpenAI互換サーバーの起動例があり、上流ISTA-DASLabのmmprojによる画像入力とMTP drafterの利用にも言及がある。

## 目的・背景

- 配布者は、OpenUncensored v2 rank-3 refusal basisを使って編集し、blocks 8–35の72個のdense residual writerをQ8_0にしたと説明している。編集・検証結果は配布者ページ上の報告。

## 収録ファイル

- NemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-IQ3_XXS.gguf（37.21 GB）とNemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-IQ2_S.gguf（34.28 GB）。SHA256は配布ページに掲載。画像入力用mmprojとMTP drafterはISTA-DASLabの上流配布物を利用する説明がある。

## 実行条件

- 配布ページにはllama.cpp対応の利用例があり、作者は検証に使ったコミットを7c3a212と記載。GPU上の目安はIQ3_XXSが約35.58 GB、IQ2_Sが約32.65 GBで、どちらも埋め込み用1.61 GBはシステムRAMに置く説明。実際の必要メモリは設定・環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では `llama serve -hf Abiray/NemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-GGUF:IQ2_S` でOpenAI互換サーバーを起動し、`llama cli -hf Abiray/NemoChonk-Nano-95B-A7B-Preview-Uncensored-GSQ-RCO-GGUF:IQ2_S` でターミナルから推論する。IQ3_XXSを使う場合はタグをIQ3_XXSに変更する。

## 変更履歴

- 2026-12-27: 初回登録
