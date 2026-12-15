---
name: "Gemma 4 31B it uncensored GGUF (ressl)"
genre: "model-serving"
url: "https://huggingface.co/ressl/gemma-4-31B-it-uncensored-GGUF"
model: "ressl/gemma-4-31B-it-uncensored-GGUF"
license: "apache-2.0"
downloads: 6689
likes: 10
created: "2026-07-08"
updated: "2026-07-10"
flags: ["unverified"]
risk_notes: "Q2_Kはページ上で約12 GBのファイルとされるが、12 GBのVRAMで動作する保証は確認できない。ページの拒答率・品質・性能値は配布者Robert Resslの報告で、独立検証ではない。GGUF版はテキスト専用で、画像入力を含むマルチモーダル対応は確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2119849487313281410"]
fetched_at: "2026-12-15T08:36:00.769705+00:00"
---

# Gemma 4 31B it uncensored GGUF (ressl)

## 出来ること

- Gemma 4 31B instructをabliterationしたテキスト専用GGUFモデル。配布ページは量子化版をq8_0からq2_kまで掲載し、llama.cpp、Ollama、LM Studioでの利用を案内している。配布者は拒答テストの結果を報告しているが、独立実測として確認した値ではない。

## 目的・背景

- 配布者はGoogleのgoogle/gemma-4-31B-itをベースモデルとして記載し、Robert Resslがuncensoringと各形式の作成・検証を行ったとしている。

## 収録ファイル

- 配布ページの量子化表ではq8_0は31 GB、q6_kは24 GB、q5_k_mは21 GB、q4_k_mは18 GB、q3_k_mは15 GB、q2_kは12 GB。ページ上の記載ではGGUFはテキスト専用で、画像塔を含まない。

## 実行条件

- 配布ページはGemma4 GGUFに対応する新しいllama.cppまたはOllamaビルドを要求し、2026年6月以降のビルドと記載。必要なメモリは量子化ファイルのサイズだけでは確定できず、特定のVRAM構成での動作保証は確認できない。

対応言語: モデルの自然言語対応範囲は、指定GGUF配布ページから確定できない。基盤Gemma 4についてGoogle公式資料はマルチモーダル入力とモデルサイズを説明するが、ここで確認した箇所に言語一覧はない。（出典: https://gemma.ai/models/）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例ではllama.cppで `llama-server -m gemma-4-31B-it-uncensored-biproj-q4_k_m.gguf -ngl 99 -c 8192 --reasoning-budget 0` を実行する。OllamaではModelfileに `FROM ./gemma-4-31B-it-uncensored-biproj-q4_k_m.gguf` を記述し、`ollama create gemma4-unc -f Modelfile` の後に `ollama run gemma4-unc` を実行する。ファイル名や設定は使用する量子化ファイルと環境に合わせる。

## 変更履歴

- 2026-12-15: 初回登録
