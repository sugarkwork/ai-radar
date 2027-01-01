---
name: "Agnes-3.1-Flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Preyazz/Agnes-3.1-Flash-GGUF"
model: "Preyazz/Agnes-3.1-Flash-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "掲載された速度・メモリ・品質値は配布者によるRadeon 8060S環境の測定です。別環境での再現性や、量子化版の実タスク性能は独立確認されていません。元投稿の「Q4_K_Mで画像部込み858 MiB」は数値の対応が不正確で、READMEではQ4_K_M本体36.1 GiB、F16画像エンコーダ858 MiBとして別ファイルです。4K時の必要メモリ約40～43 GiBは推算値です。"
downloads: 140
likes: 13
created: "2026-12-31"
updated: "2026-12-31"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2138838189263421840"]
fetched_at: "2027-01-01T19:47:15Z"
---

# Agnes-3.1-Flash-GGUF

## 出来ること

- Agnes 3.1 Flashをllama.cpp用GGUF量子化ファイルで実行できます。配布READMEにはテキスト・画像入力向けのllama-serverとllama-mtmd-cliの例があります。

## 目的・背景

- 配布者が基底モデルのBF16重みをGGUFに変換し、重要度行列を使った複数の量子化版と画像エンコーダを提供しています。配布者は、重みの学習・微調整は行わず量子化のみと説明しています。

## 収録ファイル

- READMEの一覧には複数のGGUF量子化版、F16/BF16の画像エンコーダ（mmproj）、重要度行列、SHA256SUMS.txt、変換用パッチが記載されています。Q4_K_M本体は36.1 GiB、F16画像エンコーダは858 MiBです。

## 実行条件

- 配布READMEの手順はllama.cppを使用し、20B n-gram表をCPU/ホストRAMに置く設定を含みます。配布者の測定はllama.cpp b13263、AMD Ryzen AI MAX+ 395 / Radeon 8060SのVulkan環境で行われています。必要メモリは量子化版、コンテキスト長、構成に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布READMEのllama-server例ではGGUF本体とmmprojを指定し、`-ot "per_layer_token_embd.weight=CPU"`でn-gram表をCPU側に置きます。`-c`はメモリに合わせて調整します。画像CLIでは同じ本体とmmprojに加え`--image`を指定します。

## 変更履歴

- 2027-01-01: 初回登録
