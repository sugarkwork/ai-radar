---
name: "Haas-ja-v1.5 GGUF"
genre: "tts-audio"
url: "https://huggingface.co/Holy-fox/haas-ja-v1.5-GGUF"
model: "Holy-fox/haas-ja-v1.5-GGUF"
license: "apache-2.0"
downloads: 1712
likes: 0
created: "2026-12-18"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Holy_fox_LLM/status/2133780521650204857"]
fetched_at: "2026-12-24T12:26:09.871485+00:00"
---

# Haas-ja-v1.5 GGUF

## 出来ること

- Third Intelligenceの日本語音声認識モデル Haas-ja-v1.5 をGGUF形式で利用するためのモデル配布ページ。

## 目的・背景

- モデルカードでは、Haas-ja-v1.5のGGUF版として案内されています。

## 収録ファイル

- GGUF形式の量子化ファイルを掲載。モデルカードにQ6_K、Q8_0、F16、F32などのファイル情報があります。

## 実行条件

- モデルカードは入力音声を16 kHzのモノラル音声としています。実際の動作環境や性能は利用するspeech.cppの版、量子化ファイル、ハードウェアに依存します。

対応言語: 日本語音声の認識モデルとして配布。確認したモデルカードには他言語の対応範囲の記載なし。（出典: https://huggingface.co/Holy-fox/haas-ja-v1.5-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例: `hf download holy-fox/haas-ja-v1.5-GGUF --include "*.gguf" --local-dir models`。speech.cpp側のHaas対応手順とオプションは、利用する版の公式ドキュメントを参照してください。

## 変更履歴

- 2026-12-24: 初回登録
