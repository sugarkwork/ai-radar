---
name: "tiny-eco"
genre: "other"
url: "https://huggingface.co/n4ze3m/tiny-eco"
model: "n4ze3m/tiny-eco"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "WERなどの評価値は作者報告で、独立実測ではない。作者は評価セットを開発中に繰り返し参照したため未見ではないと明記している。また、学習データの一部に作者作成の非公開データセットが含まれる。"
downloads: 0
likes: 12
created: "2026-12-12"
updated: "2026-12-17"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132310876732408195"]
fetched_at: "2026-12-26T21:08:59Z"
---

# tiny-eco

## 出来ること

- 作者のモデルカードとREADMEによると、英語の16 kHzモノラル音声を読み取り、ファイルの文字起こしとライブ字幕を出力する。ライブ字幕は発話から約1.2秒遅れると説明されている。出力は小文字の単語で、句読点・大文字・数字は含まれない。

## 目的・背景

- 作者は、9,947,502パラメータでCPU 1スレッド実行を想定した英語音声認識器として公開している。モデルカードでは7つの公開英語テストセットの平均WERを11.37%と報告している。作者は評価セットを開発中に繰り返し参照したため、未見データではないと明記している。

## 収録ファイル

- モデルカード記載の主なファイルは、tiny-eco.fp16.onnx（20.1 MB、既定）、tiny-eco.onnx（39.7 MB、32-bit）、tiny-eco.int8.onnx（14.6 MB、8-bit。作者はやや精度が低いと説明）、head.bin（0.56 MB）、words.tsv.gz（0.98 MB）、context.bin（10.0 MB）、model.json、tiny-eco.pt と bpe256.model（合計40.4 MB）。ファイルの説明とサイズは配布者の記載。

## 実行条件

- 作者の説明ではNode.jsまたはブラウザで実行でき、CPU 1スレッドを想定する。入力は16 kHzモノラル音声。公式READMEのCLI手順ではNode.jsプロジェクトの npm install と Hugging Face CLI の hf download を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの基本手順は `git clone https://github.com/n4ze3m/tiny-eco`、`cd tiny-eco`、`npm install`、`hf download n4ze3m/tiny-eco --local-dir tiny-eco --exclude 'everyday-talk*/*'`。その後、`node read.mjs talk.wav` でファイルを読み取り、`node read.mjs talk.wav --live` でライブ字幕を出力する。手順はREADMEの記載であり、この環境では実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
