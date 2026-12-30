---
name: "Qwen4-35B-A3B NVIDIA NVFP4 for Infernix"
genre: "model-serving"
url: "https://huggingface.co/wallawalla47/Qwen4-35B-A3B-NVIDIA-NVFP4-Infernix"
model: "wallawalla47/Qwen4-35B-A3B-NVIDIA-NVFP4-Infernix"
license: "apache-2.0"
downloads: 87
likes: 1
created: "2026-12-15"
updated: "2026-12-21"
flags: ["low-quality", "unverified"]
risk_notes: "モデルカードが、成果物・変換レシピ・エンジン・カード本文の多くはAI生成であり、不完全または不正確な可能性があると明記。 モデルカードは成果物、変換レシピ、実行エンジン、カード本文の大部分がAI生成で、完全または正確とは限らないと作者が明記。速度・品質値はカード記載の作者測定で、独立検証は未確認。モデルカードの確認時点はInfernix mainのcommit 755e91aa7（2026-12-15）。カードは同版で動作確認したと記す一方、Linuxでは当該モデルを実行していない。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138173496706392297"]
fetched_at: "2026-12-30T13:51:05.015077+00:00"
---

# Qwen4-35B-A3B NVIDIA NVFP4 for Infernix

## 出来ること

- Qwen4-35B-A3BのNVIDIA NVFP4量子化をInfernix向けに格納したモデル。カードによると、単一の`.infernix`ファイルにテキストモデル、MTPとDFlash2のドラフター、vision tower、proposal headなどを収録。画像・動画入力には`--vision`を指定する。カード記載の速度・品質は作者測定で、独立測定ではない。

## 目的・背景

- NVIDIAが公開したQwen4-35B-A3BのNVFP4量子化をInfernixで実行するための変換配布物。作者は、NVIDIAのメインモデルとvision towerの重みを変更せず格納し、ドラフターのみ再量子化したと説明している。

## 収録ファイル

- 主なファイルは`Qwen4-35B-A3B-NVIDIA-NVFP4-Infernix.infernix`（25,975,725,312 bytes、約26.0 GB）、変換レポート、LICENSE、NOTICE。PLE n-gramテーブルはこのリポジトリには含まれず、別途FP8またはBF16 P12の公開済みボリュームを用意して`--ngram-volume`で指定する。

## 実行条件

- モデルカードはNVIDIA RTX 5090（32 GB）で構築・調整したとし、他のGPUは未テストとしている。重みとドラフターは約21.7 GiBのVRAMを使用。FP8 n-gramテーブルは19.1 GiB、BF16 P12テーブルは32.1 GiBのRAMが記載され、ディスクにはモデル約26.0 GBとFP8テーブル約20.5 GBを見込む。カード記載の確認環境はInfernix main commit `755e91aa7`（2026-12-15）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の取得例：`hf download Wallawalla47/Qwen4-35B-A3B-NVIDIA-NVFP4-Infernix --local-dir <nvme dir>`。別途、公開済みのQwen4-35B-A3B n-gramボリュームを取得し、起動時に`--ngram-volume`で指定する。起動例は`infernix-serve.exe Qwen4-35B-A3B-NVIDIA-NVFP4-Infernix.infernix --ngram-volume <nvme dir>\Qwen4-35B-A3B-NVFP4-Infernix.ngram --max-context auto --kv-dtype int8 --spec auto --draft-tokens auto --lm-head-draft`。画像・動画には`--vision`を追加する。

## 変更履歴

- 2026-12-30: 初回登録
