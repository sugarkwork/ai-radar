---
name: "Gemma 4 26B A4B IT Ultra Uncensored Heretic GGUF"
genre: "model-serving"
url: "https://huggingface.co/llmfan46/gemma-4-26B-A4B-it-ultra-uncensored-heretic-GGUF"
model: "llmfan46/gemma-4-26B-A4B-it-ultra-uncensored-heretic-GGUF"
license: "apache-2.0"
downloads: 374258
likes: 238
created: "2026-04-07"
updated: "2026-11-19"
flags: ["unverified"]
risk_notes: "16GBで実行できるという投稿の主張は配布元資料で確認できず、必要メモリは不明。README記載の拒否率・ベンチマーク値は配布者の報告で、独立検証は確認できていない。画像入力にはREADME記載のVision Projectorファイルが必要。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2131252624481734719"]
fetched_at: "2026-12-27T21:15:37Z"
---

# Gemma 4 26B A4B IT Ultra Uncensored Heretic GGUF

## 出来ること

- 配布者は、Gemma 4 26B A4B ITをHeretic v1.2.0のArbitrary-Rank Ablation（ARA）方式で調整したモデルと説明している。READMEにはGGUF量子化版が複数掲載され、llama.cpp、LM Studio、OllamaなどGGUF対応ツールで使えると記載。画像入力には別ファイルのVision Projectorが必要とされている。

## 目的・背景

- 配布者の説明では、元モデルの拒否応答を減らす目的で調整したもの。README掲載の拒否率やベンチマーク値は配布者による報告であり、独立した評価結果としては確認していない。

## 収録ファイル

- READMEにBF16、Q8_0、Q6_K、Q5_K_M、Q5_K_S、Q4_K_M、Q4_K_S、Q3_K_L、Q3_K_MのGGUF量子化ファイルと、BF16のVision Projectorが掲載されている。

## 実行条件

- READMEはllama.cppをmacOS/Linux、WindowsのWinGet経由で導入する例を示し、Q4_K_Mを指定したserve/cliコマンドを掲載。GGUF対応ツールが必要。各量子化版の実際のメモリ要件や、投稿にある16GBでの動作は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README記載のllama.cpp例：`llama serve -hf llmfan46/gemma-4-26B-A4B-it-ultra-uncensored-heretic-GGUF:Q4_K_M`でローカルサーバーを起動、または`llama cli -hf llmfan46/gemma-4-26B-A4B-it-ultra-uncensored-heretic-GGUF:Q4_K_M`で端末から実行する。画像入力を使う場合はVision Projectorファイルも必要とREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
