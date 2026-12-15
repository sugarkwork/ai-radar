---
name: "pyannote.audio"
genre: "other"
url: "https://github.com/pyannote/pyannote-audio"
repo: "pyannote/pyannote-audio"
license: "MIT"
stars: 10911
language: "Jupyter Notebook"
created: "2016-03-07"
updated: "2026-12-03"
forks: 1156
open_issues: 49
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 16
size_kb: 277172
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/RoundtableSpace/status/2121660683788144658"]
fetched_at: "2026-12-15T23:36:12.501426+00:00"
---

# pyannote.audio

## 出来ること

- 話者ダイアライゼーションを行うPythonツールキット。事前学習済みパイプラインを使い、音声中の話者ごとの発話区間を出力できる。README記載のベンチマークや性能評価はプロジェクト側の報告であり、ここで独立検証したものではない。

## 目的・背景

- 音声を話者ごとの区間に分けるためのオープンソースツールキット。投稿では営業通話の成約・失注理由を分析するスタックの一部として挙げられているが、このREADMEが説明する機能は話者ダイアライゼーションであり、商談理由の判定機能は確認できない。

## 依存関係

- READMEはPyTorchを基盤とし、音声デコードにtorchcodecを使うためffmpegが必要と説明している。

## 実行条件

- Community-1の例はローカル実行。READMEはpyannote.audioのインストール、モデル利用条件への同意、Hugging Faceアクセストークンの作成を案内している。GPUへの転送例もあるが、GPUは必須とは記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ffmpegを用意し、`uv add pyannote.audio`または`pip install pyannote.audio`でインストールする。Hugging Faceで`pyannote/speaker-diarization-community-1`の利用条件に同意してアクセストークンを作成し、READMEのPython例で`Pipeline.from_pretrained("pyannote/speaker-diarization-community-1", token="HUGGINGFACE_ACCESS_TOKEN")`を読み込み、`pipeline("audio.wav")`を実行する。これは公式README掲載の手順であり、実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録
