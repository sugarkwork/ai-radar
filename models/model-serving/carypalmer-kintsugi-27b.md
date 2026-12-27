---
name: "Kintsugi-27B"
genre: "model-serving"
url: "https://huggingface.co/CaryPalmer/Kintsugi-27B"
model: "CaryPalmer/Kintsugi-27B"
license: "apache-2.0"
downloads: 17909
likes: 103
created: "2026-11-20"
updated: "2026-12-10"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2124671659110203747"]
fetched_at: "2026-12-27T06:34:37Z"
---

# Kintsugi-27B

## 出来ること

- Qwen3.8-27Bを基にしたGGUFモデル。モデルカードは、長いコンテキストを使う対話やエージェント、ツール利用、コーディング用途を案内している。作成者掲載の評価にはAppWorld、BFCL、HumanEval、長文リコールなどがあるが、ページは評価セットごとの開発利用状況も明記し、「結果が新しいタスクにも当てはまるとは限らない」と説明している。

## 目的・背景

- 配布者の説明では、27Bモデルの重みを低ビット量子化し、長いコンテキストを扱えるようにすることが狙い。モデルカードは262,144トークンのコンテキストと12GB GPUでの利用を掲げている。ベンチマーク値や性能説明は配布者による報告であり、この掲載では独立に再測定していない。

## 収録ファイル

- 配布ページに `Kintsugi-27B-12G.gguf`（約10.5 GB）を掲載。オプションとしてDFlash2 drafterのGGUFも掲載されている。ページ上のライセンス表示はApache-2.0。

## 実行条件

- 配布者のクイックスタートではWindows/LinuxのNVIDIA環境を案内し、WindowsはNVIDIA driver 580以降、Linuxは570以降とglibc 2.34以降を記載。対応GPUや実行方法は配布バンドルと利用するランタイムによって異なる。モデルカードにはllama.cpp経由でmacOS、Linux、Windowsから利用するコマンドも掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppを導入し、`llama serve -hf CaryPalmer/Kintsugi-27B:Q4_0` でローカルサーバーを起動するか、`llama cli -hf CaryPalmer/Kintsugi-27B:Q4_0` でターミナルから実行する。Windows/Linux向け配布バンドルを使う場合は、モデルファイルをバンドルの `models` フォルダーに置き、Windowsは `start-server.ps1 -Wait`、Linuxは `./start-server.sh --wait` を実行する手順がある。

## 変更履歴

- 2026-12-27: 初回登録
