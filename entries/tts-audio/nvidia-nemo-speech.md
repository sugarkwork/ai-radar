---
name: "NVIDIA NeMo Speech"
genre: "tts-audio"
url: "https://github.com/NVIDIA-NeMo/Speech"
repo: "NVIDIA-NeMo/Speech"
license: "Apache-2.0"
stars: 18858
language: "Python"
created: "2019-08-05"
updated: "2026-12-21"
forks: 3719
open_issues: 460
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 545329
archived: false
flags: ["unverified"]
risk_notes: "添付READMEが途中で切れているため、Docker以降の記載は確認できていません。言語対応はREADMEに明記された特定モデルの説明に限ります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135073565380694142"]
fetched_at: "2026-12-22T00:30:59.808176+00:00"
---

# NVIDIA NeMo Speech

## 出来ること

- 公式READMEは、音声認識（ASR）、音声合成（TTS）、Speech LLMを含む音声モデルの作成、カスタマイズ、デプロイ向けのツールキットと説明しています。READMEでは、MagpieTTS v2607が日本語を含む12言語に対応すると記載されています。これはREADME上の説明であり、個別環境での品質や動作を確認したものではありません。

## 目的・背景

- READMEによると、研究者やPyTorch開発者が既存コードと事前学習済みチェックポイントを利用して音声モデルを扱うためのプロジェクトです。

## 依存関係

- READMEに記載された最低条件はPython 3.12以上、PyTorch 2.7以上です。学習にはNVIDIA GPUとCUDAが必要で、推論では推奨とされています。

## 実行条件

- READMEでは、既存のPython/PyTorch/CUDA環境にインストールする方法と、`uv.lock`に基づくテスト済み構成を案内しています。推奨構成としてPython 3.13、PyTorch 2.12、CUDA 13.2が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順は、公式リポジトリをcloneして`Speech`ディレクトリに移動し、`uv sync --extra all --extra cu13`を実行するものです。CUDA 12.xでは`--extra cu12`を使い、Linuxでは`cu12`と`cu13`のどちらか一方を指定すると説明されています。

## 変更履歴

- 2026-12-22: 初回登録
