---
name: "Qwen4-35B-A3B-Basalt"
genre: "model-serving"
url: "https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt"
model: "jesdga/Qwen4-35B-A3B-Basalt"
license: "apache-2.0"
downloads: 5900735
likes: 1293
created: "2026-12-04"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "性能・品質の数値は配布者が記載した評価結果で、独立検証ではありません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130967520664309985"]
fetched_at: "2026-12-28T02:21:43.997693+00:00"
---

# Qwen4-35B-A3B-Basalt

## 出来ること

- Basaltで実行するQwen4-35B-A3Bの量子化モデルを配布。モデルカードによると、画像・動画入力に対応し、OpenAI互換およびAnthropic互換APIを提供するBasaltエンジンで利用する。

## 目的・背景

- 配布者は、このファイルを公式Qwen BF16チェックポイントから作成した量子化・再梱包版と説明し、公式Qwenリリースではないと明記している。

## 収録ファイル

- NVFP4版 `Qwen4-35B-A3B-NVFP4.basalt` は34.4 GB（32.0 GiB）、MXFP8版 `Qwen4-35B-A3B-MXFP8.basalt` は61.9 GB（57.6 GiB）。モデルカードには各ファイルのSHA-256も掲載されている。

## 実行条件

- 配布者の記載ではNVIDIA Blackwell GPU（sm_120）が必要。NVFP4版はBasalt 0.7.0以降、MXFP8版はBasalt 0.7.2以降。16 GB GPUでは一部のexpertをシステムRAMに置き、32 GB GPUでは全expertをGPUに置けるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models` の後、`bin/basalt serve models/Qwen4-35B-A3B-NVFP4.basalt` を実行。MXFP8版ではダウンロード対象ファイル名を置き換える。

## 変更履歴

- 2026-12-28: 初回登録
