---
name: "FITQ — Fewest-Instruction Trellis Quantization"
genre: "model-serving"
url: "https://github.com/Morrowmake/fitq"
repo: "Morrowmake/fitq"
license: "Apache-2.0"
stars: 220
language: "Python"
created: "2026-12-02"
updated: "2026-12-26"
forks: 37
open_issues: 21
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 144653
archived: false
flags: ["unverified"]
risk_notes: "README本文は提供範囲で途中までのため、依存関係、完全な実行条件、最短の変換手順は確認できない。速度・品質に関する数値や効果はREADMEの説明であり、独立検証として確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132431790979600780"]
fetched_at: "2026-12-26T18:15:34.644242+00:00"
---

# FITQ — Fewest-Instruction Trellis Quantization

## 出来ること

- READMEによると、FITQ 2.0は圧縮ニューラルネットワーク重み用のバイナリ/safetensors形式仕様で、参照適合確認資料を含む。別プロジェクトのfitq量子化器はHugging FaceのdenseおよびMixture-of-ExpertsモデルからFITQ 2.0チェックポイントを作成、検証、評価する参照コンバーターとして説明されている。READMEはCUDA、ROCm/HIP、Apple Silicon Metalの各対応を記載している。

## 目的・背景

- READMEでは、FITQ 2.0形式は重みのデコード命令数を抑え、ルックアップテーブルを使わず整数演算で復号する設計と説明されている。また、直接INT8出力、Hadamard回転、複数の量子化幅、Hugging Face形式のsharded safetensorsコンテナを特徴として挙げている。速度・品質に関する効果はREADME上の説明で、独立検証済みとは確認していない。

## 依存関係

- READMEに掲載されたCPU参照リーダーの例ではPythonとNumPyを使用する。量子化器全体の依存関係は提供されたREADME本文から確認できない。

## 実行条件

- READMEは、形式の参照検証がCPUのみで行えるとし、形式確認用のPythonコマンド例を掲載している。量子化器はNVIDIA CUDA、AMD ROCm/HIP、Apple Silicon Metal向け機能を記載しているが、各環境の詳細な要件は提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの形式検証例：`python3 check_spec_20.py`。独立Python参照リーダーのベクトル確認例：`python3 reader2/fitq_read.py --check vectors_v2/EXPECTED.json`。これらは形式の確認手順であり、モデル量子化の実行手順は提供されたREADME本文から確認できない。

## 変更履歴

- 2026-12-26: 初回登録
