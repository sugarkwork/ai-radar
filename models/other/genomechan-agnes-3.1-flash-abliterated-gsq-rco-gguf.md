---
name: "Agnes-3.1-Flash-abliterated GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/genomechan/Agnes-3.1-Flash-abliterated-GSQ-RCO-GGUF"
model: "genomechan/Agnes-3.1-Flash-abliterated-GSQ-RCO-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "PPL・拒否率・RTX 3090の速度/VRAM値は配布者が記載した評価結果で、独立した再測定は未確認。16/24/32GBは配布者によるGPU向け区分で、共有PLEファイルは別途必要。日本語はモデルページのタグにはあるが、公式READMEは対応言語として英語・中国語のみを明記しており、日本語の機能対応は確認できない。"
downloads: 0
likes: 6
created: "2027-01-01"
updated: "2027-01-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139179383005057371"]
fetched_at: "2027-01-02T02:38:50.511413+00:00"
---

# Agnes-3.1-Flash-abliterated GSQ-RCO GGUF

## 出来ること

- Agnes 3.1 Flashを無検閲化したBF16派生モデルを、GSQ-RCOで量子化したllama.cpp向けGGUFとして配布。配布者は16GB、24GB、32GB向けの各ビルドを掲載し、画像・動画入力には任意のmmprojが必要と説明している。

## 目的・背景

- 配布者の説明では、BF16ベースから複数のVRAM向けに非均一混合精度の量子化モデルを提供し、共有PLE n-gramテーブルをCPU RAMへオフロードする構成。PPL維持率や拒否率などの数値は配布ページ記載の評価であり、他環境での品質や実用性を保証するものではない。

## 収録ファイル

- 各量子化ビルドのGGUF shard 1と割当manifest、全ビルド共通のQ8_0 PLE/engramテーブル（約20.27 GiB）、任意の画像・動画用mmproj。PLEテーブルは全ビルドで必要。

## 実行条件

- 配布ページ記載ではqwen4expおよびQ2_0対応のllama.cppビルドが必要。モデル本体のVRAM区分とは別に、約20.27 GiBのPLEテーブルを保持するシステムRAMが必要となる。mmprojは画像・動画入力時に必要。使用環境によって必要メモリは変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、量子化モデルを`-m`で指定し、PLEファイルを`--ple`で渡し、画像・動画を使う場合は`--mmproj`を指定して`llama-server`を起動する。例は24GB版、`-c 32768`、`-ngl 99`、`-fa on`、`--jinja`、CPUオフロード設定を使用。対応ビルドやモデルファイルの配置条件は配布ページを参照。

## 変更履歴

- 2027-01-02: 初回登録
