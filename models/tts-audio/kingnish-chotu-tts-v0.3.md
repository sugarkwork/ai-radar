---
name: "Chotu-TTS v0.3"
genre: "tts-audio"
url: "https://huggingface.co/KingNish/Chotu-TTS-v0.3"
model: "KingNish/Chotu-TTS-v0.3"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードと作者のリポジトリが示す性能値・品質値は作者側の記載であり、独立実測ではありません。記載された実行環境・評価条件の詳細は十分に確認できず、実用性と再現性は未確認です。"
downloads: 1209
likes: 264
created: "2026-11-26"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135176717774074326"]
fetched_at: "2026-12-22T01:18:24.965324+00:00"
---

# Chotu-TTS v0.3

## 出来ること

- 英語テキストから24 kHzモノラル音声を生成するTTSモデル。モデルカードには8種類の米国・英国英語の音声と、音声チャンクを生成するストリーミング機能が記載されています。作者の記載ではINT8 ONNX版の一つは0.973 MB、約96倍速、別のINT8版は1.282 MB、125倍速です。これらは作者側の提示値です。

## 目的・背景

- 作者は、CPUやエッジ環境で利用できる小型のストリーミング音声合成を目的として説明しています。カードではモデル構造の概要として、ストリーミングデコーダー、話者ベクトルによるFiLM条件付け、FFTボコーダーを挙げています。

## 収録ファイル

- モデルカードにはINT8 ONNX版2種（int8_all、int8_mm）とFP32版、語彙ファイル、8種類の音声ベクトルおよび音声サンプルが記載されています。各音声ベクトルは224個のfloat32値（896バイト）との説明です。

## 実行条件

- 作者のリポジトリREADMEはONNXバックエンドをCPU・エッジ向けの推奨として案内し、PythonパッケージのONNX用追加依存を含むインストール例を掲載しています。モデルカードでは出力を24 kHzモノラルfloat32と説明。対応自然言語は英語（米国・英国の音声）として案内され、日本語音声への対応は確認できません。

対応言語: 英語の音声合成。モデルカードに米国英語・英国英語の音声各種を掲載。（出典: https://huggingface.co/KingNish/Chotu-TTS-v0.3）
日本語対応: 日本語音声合成の対応は確認できない。モデルカードが明記する音声は米国英語・英国英語。（出典: https://huggingface.co/KingNish/Chotu-TTS-v0.3）

## 使い方

- モデルカードの例では `pip install chotu-tts` の後、Pythonから `OnnxBackend` と `get_onnx_model_path`、`get_vocab_path`、`get_voice_path` を読み込み、バックエンドを初期化して `tts.synthesize(テキスト, voice=..., voice_path=...)` で合成します。ストリーミングは `tts.stream(...)` が返すチャンクを順に再生します。CLI例は `chotu-tts synth "Hello world" --backend onnx --out hello.wav`。詳しい依存指定を含む手順は作者のリポジトリREADMEを参照してください。

## 変更履歴

- 2026-12-22: 初回登録
