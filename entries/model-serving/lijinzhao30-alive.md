---
name: "ALIVE"
genre: "model-serving"
url: "https://github.com/lijinzhao30/ALIVE"
repo: "lijinzhao30/ALIVE"
stars: 144
forks: 1
open_issues: 1
size_kb: 203174
language: "Python"
created: "2026-11-16"
updated: "2026-12-09"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 14
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2123540067629089236"]
fetched_at: "2026-12-25T06:23:49.408380+00:00"
---

# ALIVE

## 出来ること

- 作者の説明では、動画を継続的に監視し、指定条件が成立した際に応答する。複数の依頼を維持して指示変更に合わせて更新し、情報不足時には確認や具体的な操作をユーザーに求める。

## 目的・背景

- ストリーミング動画モデルが依頼を個別に扱う課題に対し、継続監視、タスク調整、追加情報の要求を統合する研究実装。作者は対照的な教師あり微調整とBACAによる強化学習の二段階学習を説明している。

## 依存関係

- ローカルWebデモはALIVE-8B、Qwen3-ASR-1.7B、Qwen3-TTS-12Hz-1.7B-CustomVoiceを使用する。setup.pyが分離環境の構築とASR/TTSモデルの取得を行い、ALIVE-8Bは別途取得する。

## 実行条件

- README記載のWebデモ環境はLinux、Python 3.12、GPU 2基。ALIVE用に1基、ASR/TTS共有用に1基を使用する。GPUの必要VRAMは添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてWeb_Inferenceへ移動し、python3.12 scripts/setup.pyを実行する。huggingface-cli download ALIVE-Team/ALIVE --include "ALIVE-8B/*" --local-dir models/ALIVE でモデルを取得する。config.example.jsonをconfig.jsonにコピーし、model_pathをmodels/ALIVE/ALIVE-8Bに設定してpython3.12 start.pyを実行する。

## 変更履歴

- 2026-12-25: 初回登録
