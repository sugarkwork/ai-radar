---
name: "DeepSeek-V4.1-Flash-1214 & Fast (ROCMFP GGUF for Lucebox)"
genre: "model-serving"
url: "https://huggingface.co/Lucebox/DeepSeek-V4.1-Flash-1214-ROCMFP-GGUF"
model: "Lucebox/DeepSeek-V4.1-Flash-1214-ROCMFP-GGUF"
license: "mit"
downloads: 93585
likes: 2
created: "2026-12-14"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "ベンチマークは配布者の報告であり、独立検証していない。掲載された起動手順は文書上の例で、実機での動作再現は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2135006802190516451"]
fetched_at: "2026-12-21T20:40:07Z"
---

# DeepSeek-V4.1-Flash-1214 & Fast (ROCMFP GGUF for Lucebox)

## 出来ること

- DeepSeek-V4.1-Flash-1214を基にしたROCMFP量子化GGUFを配布するモデルカード。Fast版、DSpark drafter、vision encoderなどのファイルを掲載し、`luce_server` ROCm engineでの利用手順を案内している。

## 目的・背景

- 配布者は、AMD Radeon AI PRO R9700とRyzen AI MAX+ PRO 495を使う192 GB構成向けに作成したと説明している。配布者のカスタムベンチマークでは、Fast版は基準版より出力トークン数が21.7%少なく、正答率が86.2%から88.5%に上がったと報告されている。独立検証結果ではない。

## 収録ファイル

- モデルカード記載の主なファイルは、Fast ROCMFP2S MIX10 IM1214（388 GB）、基準 ROCMFP2S MIX10 IM1214（388 GB）、ROCMFP23S IM1214（405 GB）、DSpark draft Q2K Q4K（4.6 GiB）、DSpark draft MXFP4 Q8（7.4 GiB）、mmproj BF16（0.90 GiB）。

## 実行条件

- 掲載の起動例は192 GBのLucebox構成（AMD Radeon AI PRO R9700 + Ryzen AI MAX+ PRO 495）で、全エキスパートをメモリ常駐させる想定。配布者は1214版のモデル本体に1214版のdrafterとmmprojを組み合わせるよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の手順では、`hf download Lucebox/DeepSeek-V4.1-Flash-1214-ROCMFP-GGUF DeepSeek-V4.1-Flash-1214-Fast-ROCMFP2S-MIX10-IM1214.gguf DeepSeek-V4.1-Flash-1214-DSpark-draft-Q2K-Q4K.gguf DeepSeek-V4.1-Flash-1214-mmproj-BF16.gguf --local-dir models/ds41-1214`でファイルを取得し、`./server/build/luce_server models/ds41-1214/DeepSeek-V4.1-Flash-1214-Fast-ROCMFP2S-MIX10-IM1214.gguf --profile ds41-r9700-gorgon --draft models/ds41-1214/DeepSeek-V4.1-Flash-1214-DSpark-draft-Q2K-Q4K.gguf --mmproj models/ds41-1214/DeepSeek-V4.1-Flash-1214-mmproj-BF16.gguf --port 8080`で起動する。これは配布者の文書上の例で、実機での再現は未確認。

## 変更履歴

- 2026-12-22: 初回登録
