---
name: "Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF"
genre: "model-serving"
url: "https://huggingface.co/alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF"
model: "alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF"
license: "apache-2.0"
downloads: 397426
likes: 416
created: "2026-12-06"
updated: "2026-12-18"
flags: []
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134600201570549793"]
fetched_at: "2026-12-21T01:27:11.454196+00:00"
---

# Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF

## 出来ること

- GGUF形式のQwen4-35B-A3B量子化モデル。作者のモデルカードにはIQ3_XXS（15.54 GB、GPU上14.03 GB）とIQ3_S（16.61 GB、GPU上15.11 GB）、共有のIQ4_NL n-gram PLEテーブルなどの収録物が記載されている。Strata経由のテキスト生成と、CPU Vision encoderを使った画像入力の手順も掲載されている。

## 目的・背景

- 作者は、StrataのCUDA sm_86向けフォークでQwen4-35B-A3Bの推論を行い、量子化モデルやDFlash 2、int8 KV cache、control vector等を組み合わせる構成として説明している。性能・品質の数値は作者が示した評価結果であり、この登録で独立に再現・検証したものではない。

## 収録ファイル

- モデルカード記載の主要ファイルは、IQ3_XXSまたはIQ3_Sの分割GGUF、共有のngram/Qwen4-35B-A3B-ngram-IQ4_NL.gguf、mmproj-F16.gguf、qwen4-35b-a3b-cvec-nht.gguf、dflash2-q4_0-sel4.pack、expert-profile-40x256.bin、configs/*。IQ3_XXSとIQ3_Sは第2 shardとして同一のn-gramファイルを共有するため、llama.cppやLM Studioで使う場合はモデルカードにあるシンボリックリンクまたはリネーム手順が必要とされる。

## 実行条件

- モデルカードのStrataビルド要件はCUDA 12.8以上、CMake 3.24以上、Ninja、Python 3.10以上とnumpy・regex。掲載の単一GPU実行例はRTX 3090向けで、CMAKE_CUDA_ARCHITECTURES=86を指定し、モデルカードでは256K int8 KVと全10,240 expertsのVRAM常駐を主張している。GPU・メモリ構成による実用性は環境依存。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の掲載手順は、StrataをcloneしてengineとCPU VisionをCMake/Ninjaでビルドし、Hugging Face CLIのhf downloadでIQ3_XXS量子化・n-gram・vision projector・control vector・DFlash 2 pack・expert profile・configsを取得する。続いてterminal/tools/qwen4_split_gguf.pyとterminal/tools/iq_pack.pyを実行してpackを作成し、terminal/serve/server.pyを--engine strataおよび1x3090用configで起動する。例ではポート18451を使用。詳細なコマンドと2 GPU batching例はモデルカードに記載。

## 変更履歴

- 2026-12-21: 初回登録
