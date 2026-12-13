---
name: "M5-TTS: A Mini-Scale Multilingual and Multi-Dialect Text-to-Speech Language Model with Multi-Token Prediction"
genre: "tts-audio"
url: "https://arxiv.org/abs/2611.10162"
published: "2026-11-06"
flags: []
type: "article"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/AudioAndSpeech/status/2120245349918908691"]
fetched_at: "2026-12-13T02:20:55.640535+00:00"
---

# M5-TTS: A Mini-Scale Multilingual and Multi-Dialect Text-to-Speech Language Model with Multi-Token Prediction

## テーマ

- 50Mパラメータ（音声コーデックを除く）の多言語・中国語方言対応の音声合成モデルM5-TTSについて、階層的なマルチトークン予測、GRPOによる後学習、CPUストリーミング向け推論最適化を説明する論文。

## 著者の主張

- 著者らは、音声類似度とポーズの全体報酬に、文字誤り率（CER）に基づく局所フィードバックを加えるGRPO後学習を報告している。また推論では、バックボーンとデコーダのKVキャッシュ再利用、ストリーミングのチャンクサイズ調整、CPU向けONNX Runtime最適化などを記述。評価ではSeed-ZHでCER 1.37%、Seed-ENでWER 2.91%、Intel Xeon Gold 6530の4コアでRTF 0.653、初回チャンク遅延225ms（warm）を報告している。これらは論文著者による報告値で、独立した実測結果ではない。

## 裏取り・注意点

- 論文は学習・後学習・推論最適化の手法を記し、推論コード等の公開予定と公式リポジトリを案内している。照合した公式READMEには、推論コード、学習手順、ボイスクローニング例、CPU/GPUのONNX実行例がある。README記載の導入条件はPython 3.10・Linux x86_64推奨で、PyTorch GPU推論ではFlashAttention 2と対応CUDA環境が必要。READMEは論文より詳細な現行リリース手順を掲載しているため、論文記載の研究手法と利用手順は区別する。著者報告の性能は本文の評価設定に依存し、ここでは動作や性能を独立検証していない。

対応言語: 音声合成の対象として、中国語、英語、ドイツ語、フランス語、日本語、韓国語を記載。中国語方言は広東語（Yue）と四川語（Chuan）も記載。（出典: https://github.com/ASLP-lab/M5-TTS）
日本語対応: 日本語テキストの音声合成に対応すると公式READMEに記載。論文では日本語をMiniMax多言語評価の対象とし、CERで評価したと記載。（出典: https://github.com/ASLP-lab/M5-TTS）

## 出典

- 論文・公開日・著者の主張: https://arxiv.org/abs/2611.10162 、本文 https://arxiv.org/html/2611.10162v1
公式README（論文から案内されるリポジトリ）: https://github.com/ASLP-lab/M5-TTS

## 変更履歴

- 2026-12-13: 初回登録
