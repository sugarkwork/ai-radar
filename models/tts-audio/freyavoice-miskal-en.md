---
name: "miskal-en"
genre: "tts-audio"
url: "https://huggingface.co/freyavoice/miskal-en"
model: "freyavoice/miskal-en"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカード本文は取得できなかったため、公式サイトと公式READMEを参照。精度・速度・RAMの数値は作者測定。公式サイトには旧形式の.lct2、現行READMEには.fryの例があり、配布ファイルの版に合わせた指定が必要。"
downloads: 149
likes: 22
created: "2026-12-15"
updated: "2026-12-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133398286035763496"]
fetched_at: "2026-12-25T08:07:14Z"
---

# miskal-en

## 出来ること

- CPUで音声を文字起こしする小型ASRモデル。作者によると約5.9 MBで、7種類の英語テストセットの平均WER 11.34%、CER 6.30%。別配布の言語モデル付き版ではWER 10.67%、CER 6.15%と報告されている。

## 目的・背景

- CPU環境で音声認識を動かすための軽量モデル。公式実装は量子化された重みと共有エンコーダーブロック、RNN-Tデコーダーを使用する。出力は小文字で、句読点や単語タイムスタンプは付かない。

## 収録ファイル

- 公式READMEでは音響モデルmiskal-en.fryとSentencePieceのspm-en-1024-v1.modelを使用。旧版miskal-en.lct2も利用可能と説明されている。言語モデル付き版には別途.miskal-en-lm.tlmではなく、miskal-en-lm.tlmを指定する。

## 実行条件

- PythonパッケージはPython 3.9以上、NumPy。Linux x86-64/ARM64、macOS Intel/Apple Silicon、Windows x86-64向けwheelを提供と記載。WAV以外の音声・動画形式にはFFmpegが必要。Rust版の標準ビルドはx86-64-v3を前提とし、AVX2非対応CPU向けのビルド方法も記載。

対応言語: 英語（miskal-enの音声入力・文字起こし出力）。（出典: https://raw.githubusercontent.com/freyavoiceai/miskal/main/python/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- pip install miskalで導入し、miskal run speech.wavで文字起こしする。初回にモデルを取得する。オフライン利用には事前にmiskal downloadを実行するか、モデルディレクトリを指定する。Pythonではimport miskal後、miskal.transcribe('speech.wav')['text']で結果を取得できる。

## 変更履歴

- 2026-12-25: 初回登録
