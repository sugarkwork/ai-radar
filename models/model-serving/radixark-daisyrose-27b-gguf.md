---
name: "RadixArk DaisyRose-27B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/RadixArk/DaisyRose-27B-GGUF"
model: "RadixArk/DaisyRose-27B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「48GB」区分は投稿者の推奨。公式カードではQ8_0ファイルは29.0 GBと確認できるが、必要VRAMや48GB環境での実行可否は明記されていない。投稿のTerminal-Bench 4.1の5.6から12.0への改善、長時間Agentタスクでの学習効果はこのGGUF READMEでは確認できず、独立検証も未確認。"
downloads: 77915
likes: 39
created: "2026-11-19"
updated: "2026-11-19"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127208404653601021"]
fetched_at: "2026-12-15T08:14:58Z"
---

# RadixArk DaisyRose-27B-GGUF

## 出来ること

- RadixArkは、このリポジトリをDaisyRose-27BのGGUF量子化ファイル集と説明し、llama.cpp、Ollama、LM Studioでのローカル推論向けとしています。Q8_0ファイルは29.0 GBと記載されています。

## 目的・背景

- 配布者によると、DaisyRose-27BはQwen3.8-27BをRadixArkが追加学習したモデルです。このリポジトリにはそのGGUF量子化版が収録されています。

## 収録ファイル

- READMEにはQ2_K_XL（10.0 GB）、Q3_K_XL（13.2 GB）、Q4_K_M（16.6 GB）、Q4_K_XL（17.7 GB）、Q5_K_M（19.9 GB）、Q6_K（22.1 GB）、Q8_0（29.0 GB）と、画像入力用のmmproj（0.9 GB）が記載されています。

## 実行条件

- READMEにはOllamaおよびllama.cppでの利用例があります。llama.cppの例ではQ4_K_XLを指定し、サーバー起動時に--jinja、-ngl 999、-c 65536を使っています。Q8_0利用時のVRAM要件や、投稿にある48GB環境での実行可否はREADMEに記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、Ollamaは `ollama run hf.co/RadixArk/DaisyRose-27B-GGUF:Q4_K_XL`、llama.cppサーバーは `llama-server -hf RadixArk/DaisyRose-27B-GGUF:Q4_K_XL --jinja -ngl 999 -c 65536` で起動します。これは公式READMEの記載手順で、ここでは実行確認していません。

## 変更履歴

- 2026-12-15: 初回登録
