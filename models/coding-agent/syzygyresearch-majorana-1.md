---
name: "Majorana 1"
genre: "coding-agent"
url: "https://huggingface.co/SyzygyResearch/Majorana-1"
model: "SyzygyResearch/Majorana-1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者が記載した評価結果で、独立した実測として確認していません。"
downloads: 3626
likes: 408
created: "2026-12-07"
updated: "2026-12-16"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2130286285369802956"]
fetched_at: "2027-01-01T23:41:41Z"
---

# Majorana 1

## 出来ること

- モデルカードによると、Inkling-2-Miniのテキストパラメータを圧縮したモデルです。1.716-bit版はGGUFで配布され、作者の llama.cpp-mach fork で実行できます。1.5-bit版の案内もあります。

## 目的・背景

- モデルカードは、26.07Bのテキストパラメータを元にした量子化形式と、容量あたりの評価スコアを紹介しています。評価値は配布者が報告したものです。

## 収録ファイル

- モデルカードには1.716-bit版の5.59 GB packed weightsと5.71 GB GGUF、1.5-bit版の4.89 GB packed weightsと5.01 GB GGUFが掲載されています。vision towerはGGUFに含まれないと記載されています。

## 実行条件

- 作者の手順では、CUDAを有効にしてSyzygyResearch/llama.cpp-machをビルドします。高速デコード経路はCUDA向けで、Ampere、Hopper、Blackwell向けに調整したとの説明があります。他のバックエンドではcodec処理がCPU実行になると記載されています。通常のmainline llama.cppでは圧縮コードを読み込めないとの説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の基本手順は、リポジトリをcloneし、`cmake -B build -DGGML_CUDA=ON`、`cmake --build build --config Release -j`でビルドした後、`llama-cli -hf SyzygyResearch/Majorana-1-GGUF -ngl 99 -fa on -c 32768 --temp 1.0`を実行する方法です。モデルカードには`llama-server`によるOpenAI互換APIの起動例もあります。

## 変更履歴

- 2027-01-02: 初回登録
