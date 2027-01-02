---
name: "Pine-1-Preview-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Xylolabs/Pine-1-Preview-GGUF"
model: "Xylolabs/Pine-1-Preview-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値とベンチマークは配布元の記載。カードの量子化比較はNVIDIA H200・llama.cpp・context 512での測定で、投稿記載の8Kメモリ推算や一般環境での性能を独立検証したものではない。"
downloads: 9233
likes: 0
created: "2026-12-12"
updated: "2026-12-28"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136637527717020135"]
fetched_at: "2027-01-02T00:27:03.416608+00:00"
---

# Pine-1-Preview-GGUF

## 出来ること

- Pine-1-Previewをllama.cppで使うためのGGUF量子化ファイルを提供する。Q4_K_M版にはPLE IQ4_NLテーブルを組み合わせる手順があり、カードには画像入力、ネイティブMTP speculative decoding、PLEをCPU側に置く実行例も掲載されている。

## 目的・背景

- 配布元の説明では、Pine-1-PreviewはXylolabsによる35B-A3BのマルチモーダルMoEモデルで、推論、コーディング、ツール利用を目的とし、Qwen4-35B-A3Bからfine-tuneされている。韓国語対応も配布元が記載している。

## 収録ファイル

- GGUF量子化ファイル、vision projector、MTP sidecar、PLEテーブルを掲載。配布元の表ではQ4_K_Mのファイルサイズは35.73 GB、PLEはIQ4_NL。

## 実行条件

- 配布元の手順ではllama.cpp build b12969以降が必要で、--ple external engramとdraft-mtp対応を条件としている。モデルカードはApache-2.0と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の例: `llama-server -hf Xylolabs/Pine-1-Preview-GGUF:Q4_K_M --jinja`。PLEをシステムRAMに置く例では、Q4_K_M本体と`ple-Pine-1-Preview-Q8_0.gguf`を取得し、`llama-cli -m Pine-1-Preview-Q4_K_M.gguf --ple ple-Pine-1-Preview-Q8_0.gguf -ot per_layer_token_embd=CPU --jinja`を実行する。

## 変更履歴

- 2027-01-02: 初回登録
