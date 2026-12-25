---
name: "生成AI研究室(219)：Gradium Phonon小型TTSモデルの比較・仕組み・導入手順"
genre: "tts-audio"
url: "https://make-profit.net/2026/12/17/genai-lab-219-gradium-phonon-small-tts-dec-15-three-english-models-4-5m-9-voices-6-8m-13m-11-5mb-to-22-1mb-q8-codec-2-7m-cpu-webgpu-browser-iphone-pi-5-blind-test-2851-votes-vs-kokoro-magpie-cc-by-nc/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "音質・誤り率・速度の数値はGradiumの公式ブログに掲載された作者側の評価・計測で、独立実測ではない。本文の「13M」は公式モデルカードでは13.3Mパラメータと表記。英語3モデルの重みはCC BY-NC 4.0。日本語モデルは別の40Mモデルとして記載されている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2133322402771902546"]
fetched_at: "2026-12-25T12:10:40.256753+00:00"
---

# 生成AI研究室(219)：Gradium Phonon小型TTSモデルの比較・仕組み・導入手順

## テーマ

- Gradiumの小型英語TTSモデルPhonon 4.5M、6.8M、13Mを紹介し、モデルサイズ、音声品質と速度に関する作者の評価、仕組み、導入例を整理した記事。

## 著者の主張

- 記事は、q8量子化時のモデルサイズを11.5〜22.1MBとし、Phonon 13Mは旧31Mより難文の誤り率が低く、ブラインド聴取でも好まれたと紹介。MacのCPU・WebGPU、iPhone、Raspberry Pi 5などの速度値も掲載している。いずれも記事中で作者側の評価・計測として扱われている。CLI例は `uvx ptts --lang en --model hf://gradium/phonon-13m-en "..." -o out.wav`。

## 裏取り・注意点

- Gradiumの公式ブログは3モデルの英語対応、q8サイズ、音質比較の評価条件、選定機器での速度値、モデルの仕組みとCLI実行例を説明している。公式モデルカードは13Mモデルを13.3Mパラメータと記載し、英語TTS、24 kHz出力、CC BY-NC 4.0を明記。日本語は別モデル phonon-40m-ja。記事筆者は未実測と明記しており、記載された比較・速度を独立検証した結果としては扱えない。

対応言語: 記事の主題であるPhonon 4.5M、6.8M、13.3Mモデルは英語。別モデルとしてPhonon 40Mには日本語版がある。（出典: https://huggingface.co/gradium/phonon-13.3m-en）
日本語対応: 英語の小型3モデルは英語対応。日本語は別モデル phonon-40m-ja として提供される。（出典: https://huggingface.co/gradium/phonon-13.3m-en）

## 出典

- 記事内で参照されるGradium公式ブログ、Phonon 13.3M英語モデルカード、Phonon 40M日本語モデルカード。

## 変更履歴

- 2026-12-25: 初回登録
