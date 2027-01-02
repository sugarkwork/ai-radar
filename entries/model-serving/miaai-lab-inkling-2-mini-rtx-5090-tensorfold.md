---
name: "Inkling 2 Mini on RTX 5090 (TensorFold)"
genre: "model-serving"
url: "https://github.com/MiaAI-Lab/Inkling-2-Mini-RTX-5090-TensorFold"
repo: "MiaAI-Lab/Inkling-2-Mini-RTX-5090-TensorFold"
license: "Apache-2.0"
stars: 34
language: "Shell"
created: "2026-11-25"
updated: "2026-11-30"
forks: 5
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 756
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとRTX 5090実機での性能測定とチェックは未実施。掲載された数値とチェック結果はRTX PRO 6000での作者報告であり、5090での実用性・再現性は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2126602645125071285"]
fetched_at: "2027-01-02T14:51:24.713553+00:00"
---

# Inkling 2 Mini on RTX 5090 (TensorFold)

## 出来ること

- READMEでは、Inkling 2 Miniを単一のNVIDIA GeForce RTX 5090上でTensorFold経由で提供し、OpenAI・Anthropic互換APIとして使う構成を説明。CUDA画像入力（PNG、JPEG、WebP）、構造化出力、tool callingにも触れている。これらの機能説明はREADMEの記述に基づく。

## 目的・背景

- RTX 5090向けのTensorFold構成を提供するリポジトリ。READMEはRTX PRO 6000向け構成からの移植とし、32 GiBのVRAM予算に合わせてKV領域を調整すると説明している。

## 依存関係

- README記載の要件は、NVIDIA RTX 5090（32 GiB VRAM、sm_120）、x86_64 Linux、CUDA 13以降対応のNVIDIAドライバー、Docker、NVIDIA Container Toolkit。ユーザーがdockerグループに属することも要件として記載。Docker領域に約15 GB、モデルチェックポイント用に約20 GBの空き容量が必要とされる。

## 実行条件

- 既定ではGPU 0、コンテキスト長262,144、同時ストリーム1。READMEは、デスクトップ用途とGPUを共有するとVRAMを消費するため、TENSORFOLD_MEMORY_RESERVE_GIBまたはCONTEXTの調整が必要になる場合があると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてディレクトリへ移動し、`./start.sh`を実行すること。初回起動時にモデル取得、sm_120向けイメージのビルド、サーバー起動、スモークテストを行うと記載。停止は`./stop.sh`。

## 変更履歴

- 2027-01-02: 初回登録
