---
name: "Inkling-2-Mini-Humanlike-Chat-GGUF"
genre: "model-serving"
url: "https://huggingface.co/LessThanThreeAI/Inkling-2-Mini-Humanlike-Chat-GGUF"
model: "LessThanThreeAI/Inkling-2-Mini-Humanlike-Chat-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカード本文とファイル一覧を直接取得できなかったため、3種のGGUFの正確なファイル名・サイズ、利用手順の詳細、評価条件は未確認。検索インデックス上の記述を含み、実用・再現性は未確認。"
downloads: 4524
likes: 3
created: "2026-12-21"
updated: "2026-12-24"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136055799310856419"]
fetched_at: "2026-12-24T16:29:19Z"
---

# Inkling-2-Mini-Humanlike-Chat-GGUF

## 出来ること

- 配布者の説明では、16GB GPU向けのGGUF量子化モデルを提供し、会話用途を想定している。投稿には利用手順と評価結果への案内があるが、評価値や条件はこの確認では取得できていない。

## 目的・背景

- モデル名と配布者の案内から、Inkling-2-MiniをHumanlike Chat向けに調整したGGUF配布物とされる。調整目的や学習方法の詳細は確認できていない。

## 収録ファイル

- 投稿および公開ページの検索インデックスでは、16GB GPU向けに3種のGGUFが案内されている。ファイル名・サイズはモデルカード本文と一覧を直接取得できず未確認。

## 実行条件

- 検索インデックスにある配布者の記述では、量子化物のビルドにupstream ggml-org/llama.cpp（e2dd959以降、CUDA有効化など）を使用。各GGUFの必要VRAM、対応バックエンド、個別の実行条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿は利用手順の掲載を案内している。モデルカード本文を直接確認できなかったため具体的なコマンドは記載しない。

## 変更履歴

- 2026-12-24: 初回登録
