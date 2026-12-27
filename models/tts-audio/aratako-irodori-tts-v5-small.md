---
name: "Irodori-TTS-v5-Small"
genre: "tts-audio"
url: "https://huggingface.co/Aratako/Irodori-TTS-v5-Small"
model: "Aratako/Irodori-TTS-v5-Small"
license: "mit"
downloads: 0
likes: 360
created: "2026-12-07"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "英語音声は入力できるが品質は評価されておらず、日本語より低い見込みと作者が記載。音声の自然さや指示追従などについて大規模な人手評価は行われていない。利用前に音声クローンの同意など、モデルカード記載の倫理上の制限を確認すること。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131296564375392284"]
fetched_at: "2026-12-27T20:17:53Z"
---

# Irodori-TTS-v5-Small

## 出来ること

- 日本語テキストからの音声合成。話者の文章による設計、参照音声によるボイスクローン、スタイル説明、テキスト内タグによる発話制御、既存音声の続きの生成に対応するとモデルカードに記載。1回の生成は最大60秒。

## 目的・背景

- 作者は、話者・発話スタイル・局所的な発話制御を組み合わせられる日本語TTSとして公開。作者のモデルカードでは、話者設計、スタイル制御、継続生成を自動ベンチマークで評価していないと明記している。

## 収録ファイル

- Hugging Faceのモデルリポジトリで配布されるモデル重み。推論コード、導入方法、追加のcodecやウォーターマークモデルなどは作者の[公式GitHub README](https://github.com/Aratako/Irodori-TTS)を参照。READMEによれば初回実行時にモデル重み、codec、SilentCipher用モデルが取得される。

## 実行条件

- 作者のREADMEではPython 3.12以降とuvを指定。Linux/WindowsのNVIDIA CUDA 12.8または13.2、Linux/WSLのAMD ROCm、Linux/WindowsのIntel XPU、CPU実行、macOS 14以降のCPU/MPS向け導入手順を掲載。選ぶバックエンドに応じたPyTorch依存関係が必要。GPUメモリ要件の具体値は確認できず。

対応言語: 音声合成のテキスト入力は主に日本語。英語テキストも入力可能だが品質は未評価で、日本語より低い見込み。Voice captionは日本語または英語。制御タグは英語で記述。（出典: https://huggingface.co/Aratako/Irodori-TTS-v5-Small）
日本語対応: 日本語テキストからの音声合成を主目的とする。Voice captionも日本語で入力可能。（出典: https://huggingface.co/Aratako/Irodori-TTS-v5-Small）

## 使い方

- 作者READMEのCLI例では、`uv sync --extra cu128`などで環境を用意し、`uv run --no-sync python infer.py --hf-checkpoint Aratako/Irodori-TTS-v5-Small --text "こんにちは。" --voice-caption "落ち着いた声" --output-wav outputs/sample.wav`のように実行。参照音声を使う場合は`--ref-wav`を指定する。詳しい設定・条件は[公式README](https://github.com/Aratako/Irodori-TTS)を参照。

## 変更履歴

- 2026-12-27: 初回登録
