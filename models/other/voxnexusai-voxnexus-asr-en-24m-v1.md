---
name: "VoxNexus-ASR-en-24M-v1"
genre: "other"
url: "https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1"
model: "voxnexusai/VoxNexus-ASR-en-24M-v1"
license: "other"
downloads: 253
likes: 139
created: "2026-11-27"
updated: "2026-12-10"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/wildmindai/status/2131156252495360085"]
fetched_at: "2026-12-27T22:54:08Z"
---

# VoxNexus-ASR-en-24M-v1

## 出来ること

- 英語音声をテキスト化するASRモデル。モデルカードでは、ストリーミングとオフラインの両方に対応し、大文字・句読点を含む書き起こしを直接出力すると説明している。

## 目的・背景

- エッジ端末やCPU上での利用を想定した、総パラメータ数約24Mのモデルとして公開されている。カード掲載のベンチマーク値は配布者の技術レポートに基づく報告であり、独立実測ではない。

## 収録ファイル

- モデルカードによると、量子化済みMNN版とFP32 ONNX版を公開。MNNの配布物はストリーミング用のモデル一式、ONNXには参照評価用グラフが含まれる。

## 実行条件

- 入力は16 kHz・モノラル音声。Python参照手順では`sherpa-onnx`、`huggingface_hub`、`numpy`を使用し、音声読み込み例では`soundfile`も使用する。MNN版は別途VoxNexus-sherpa-mnnランタイムを利用する。商用利用は初回利用前の登録が必要で、商用製品には所定の帰属表示が必要。

対応言語: 英語の音声認識に対応。カード上の対応言語表記はEnglish (en)。（出典: https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1）
日本語対応: 日本語音声認識への対応はモデルカードに記載されていない。明記された対応言語は英語。（出典: https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1）

## 使い方

- モデルカードのPython参照手順に従い、`pip install huggingface_hub sherpa-onnx numpy`で依存パッケージを導入し、`hf download`で設定・ONNXグラフ・トークン表・チェックサムを取得する。音声を16 kHzモノラルWAVとして読み込み、`sherpa_onnx`のRecognizerで推論する。カードにはMNNランタイムを使うCLI手順も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
