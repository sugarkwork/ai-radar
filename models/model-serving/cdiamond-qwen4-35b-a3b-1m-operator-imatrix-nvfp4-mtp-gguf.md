---
name: "Qwen4-35B-A3B Operator 1M iMatrix NVFP4 MTP GGUF"
genre: "model-serving"
url: "https://huggingface.co/cdiamond/Qwen4-35B-A3B-1M-Operator-iMatrix-NVFP4-MTP-GGUF"
model: "cdiamond/Qwen4-35B-A3B-1M-Operator-iMatrix-NVFP4-MTP-GGUF"
license: "apache-2.0"
downloads: 293779
likes: 2
created: "2026-12-13"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "1Mコンテキスト時の測定はRTX PRO 4000 Blackwell SFF 24 GBで行われ、VRAM空きは作者記載で18.7 MiB。別環境での動作・再現性は未確認。stock llama.cppでは未テストで、作者は専用forkが必要と記載。forkのREADME本文は今回取得できず、パッチや実行条件の独立照合は未完了。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132690911159087396"]
fetched_at: "2026-12-26T11:13:08.113763+00:00"
---

# Qwen4-35B-A3B Operator 1M iMatrix NVFP4 MTP GGUF

## 出来ること

- Qwen4-35B-A3Bを混合精度で量子化したGGUFモデルを配布。モデルカードには、MTPヘッドとDFlash2ヘッド、n-gramテーブルを含む単一GGUF、および1M・512K・1M drafterなしの起動プロファイルが記載されている。作者は、RTX PRO 4000 Blackwell SFF 24 GBで1,040,384 tokensをKV cacheに保持した際のdecode速度をMTPあり142.0 tok/s、なし99.8 tok/sと報告している。これらは作者記載の測定値であり、他環境の性能を示すものではない。

## 目的・背景

- 作者は、単一の24 GB GPUで長いコンテキストを使うエージェント作業向けに、重み・KV cache・推論エンジンを調整したと説明。モデルカードでは、約3.72 bits-per-weightの混合精度構成と、専用llama.cpp forkが必要なことを明記している。

## 収録ファイル

- モデルカード記載: `Qwen4-35B-A3B-1M-Operator-iMatrix-NVFP4-MTP.gguf`、`run-qwen4-1m.sh`、`pin-ngram.py`、`recipe/tensor-types.txt`、`recipe/corpus-manifest.json`、`bench/`、`SHA256SUMS`。単一GGUFにはメインモデル、MTP/DFlash2ヘッド、n-gramテーブルが含まれると作者が説明している。

## 実行条件

- 作者記載の測定環境はNVIDIA RTX PRO 4000 Blackwell SFF 24 GB。起動には作者の`pich/llama.cpp` forkの`qwen4-1m-24gb`ブランチをビルドし、CUDA 12.9・GCC 14を使う手順が示されている。n-gramテーブル用に13.1 GiB以上のmemlock上限が必要と記載。1MプロファイルではVRAM空きが少なく、作者は別アプリを閉じるよう案内している。stock llama.cppでの動作は作者未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick startに従い、forkを`qwen4-1m-24gb`ブランチで取得し、CUDA向けに`llama-server`をビルドする。次に`hf download cdiamond/Qwen4-35B-A3B-1M-Operator-iMatrix-NVFP4-MTP-GGUF --local-dir ./qwen4-operator`でファイルを取得し、forkのルートから`bash ./qwen4-operator/run-qwen4-1m.sh ./qwen4-operator/Qwen4-35B-A3B-1M-Operator-iMatrix-NVFP4-MTP.gguf 512k --host 127.0.0.1 --port 8080`を実行する。1Mプロファイルの指定やmemlock等の詳細はモデルカードを参照。手順は掲載元資料に基づき、こちらで実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
