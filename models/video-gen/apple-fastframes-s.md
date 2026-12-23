---
name: "FastFrames-S"
genre: "video-gen"
url: "https://huggingface.co/apple/FastFrames-S"
license: "apple-amlr"
model: "apple/FastFrames-S"
downloads: 0
likes: 95
created: "2026-11-16"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/_akhaliq/status/2122824565185503427"]
fetched_at: "2026-12-23T08:35:06Z"
---

# FastFrames-S

## 出来ること

- テキストから832×480、81フレーム、16 fpsの動画を生成する。Appleは自己回帰型の2ステップ拡散モデルと説明している。[公式モデルカード](https://huggingface.co/apple/FastFrames-S)

## 目的・背景

- 対話的な映像生成の応答時間を短縮する研究。AppleはB200 GPU 1基で約36 ms/フレームと報告している。この値は著者による測定で、他のGPUでの速度を保証しない。[Appleの研究紹介](https://machinelearning.apple.com/research/fastframes-video-generation)

## 収録ファイル

- 公式実装ではモデル関連コード、生成スクリプト、設定、評価・学習手順を公開している。チェックポイントと外部モデルの取得方法は[公式チェックポイントガイド](https://github.com/apple-aiml-research/ml-fastframes/blob/main/docs/installation.md#checkpoints)を参照。

## 実行条件

- 公式READMEはLinux x86-64、NVIDIA GPU、CUDA 12.8対応ドライバーを指定。モデルのライセンス表記はapple-amlr。コードのライセンスはApple Sample Code Licenseで、LingBot関連には別条件がある。[公式README](https://github.com/apple-aiml-research/ml-fastframes)

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式実装のルートで uv sync を実行し、チェックポイントガイドに従って重みを配置する。その後、READMEの生成例に従い uv run python scripts/generate.py --model ff-s --checkpoint-dir checkpoints --prompt "A corgi surfing a wave at sunset" --seed 0 --output outputs/corgi.mp4 を実行する。[生成手順](https://github.com/apple-aiml-research/ml-fastframes/blob/main/docs/inference.md#generation)

## 変更履歴

- 2026-12-23: 初回登録
