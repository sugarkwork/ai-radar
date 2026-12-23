---
name: "Smart Turn v3.2"
genre: "other"
url: "https://github.com/pipecat-ai/smart-turn"
repo: "pipecat-ai/smart-turn"
language: "Python"
archived: false
stars: 1733
forks: 117
open_issues: 24
size_kb: 354
created: "2025-03-05"
updated: "2026-11-09"
license: "BSD-2-Clause"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135647216337604935"]
fetched_at: "2026-12-23T14:52:59.774585+00:00"
---

# Smart Turn v3.2

## 出来ること

- 16 kHz・モノラルPCM音声を入力し、発話の文法・調子・ペースなどを手がかりに、音声エージェントが応答するタイミングを判定するモデル。READMEでは23言語対応、CPU向けint8量子化版（8 MB）とGPU向けfp32版（32 MB）を案内している。音声認識や音声合成を含む対話システム全体ではなく、ターン判定用のモデル。

## 目的・背景

- READMEによると、VADは音声と無音を区切るが、発話の言語的・音響的な内容を考慮できない。Smart Turnは音声をテキスト化せずに扱い、韻律などの手がかりを用いて、VADを基礎にした判定を補うことを目指す。

## 依存関係

- ローカル実行手順はPython 3.12の仮想環境とrequirements.txtを使用する。READMEはPyAudioに必要な場合があるものとして、Ubuntu/DebianではPortAudio開発ライブラリとpython3-dev、macOSではHomebrew経由のPortAudioを案内している。

## 実行条件

- 入力は16 kHzのモノラルPCMで、最大8秒。READMEは軽量VAD（例: Silero）との併用を想定し、無音検出後に現在のターン全体をモデルへ渡す方法を説明している。8秒未満なら先頭にゼロ埋めし、8秒を超える場合は先頭側を切り詰める。推論中に発話が追加された場合は、新しい区間だけでなくターン全体を再度渡す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは対応23言語の中に日本語を明記している。（出典: https://github.com/pipecat-ai/smart-turn）

## 最短手順

- 公式READMEの手順: `python3.12 -m venv venv`、仮想環境を有効化し、`pip install -r requirements.txt`を実行する。必要なPortAudio開発ライブラリをOSに応じて導入した後、`python record_and_predict.py`でマイク音声の区間検出とフレーズ終端予測を実行する。アプリへの組み込みでは、リポジトリの`model.py`と`inference.py`を取得してプロジェクトに取り込み、音声を`predict_endpoint()`へ渡す例を参照する。

## 変更履歴

- 2026-12-23: 初回登録
