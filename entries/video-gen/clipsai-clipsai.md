---
name: "ClipsAI"
genre: "video-gen"
url: "https://github.com/ClipsAI/clipsai"
repo: "ClipsAI/clipsai"
license: "MIT"
stars: 631
language: "Python"
created: "2023-12-16"
updated: "2024-01-17"
forks: 117
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31593
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ViceCityAI/status/2124639061365444762"]
fetched_at: "2026-11-23T01:47:05.455103+00:00"
---

# ClipsAI

> 出典の確認日時: 2026-11-23 01:46 UTC ～ 2026-11-23 01:47 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 長尺動画を複数のクリップに分割し、動画の縦横比を16:9から9:16などに変更する。READMEでは、文字起こしを基にクリップを探し、リサイズ時には現在の話者に焦点を合わせると説明している。

## 目的・背景

- ポッドキャスト、インタビュー、スピーチ、説教など、音声中心で物語性のある動画を対象として設計されている。

## 依存関係

- README記載の導入項目はclipsai、WhisperX、libmagic、ffmpeg。動画リサイズには話者ダイアライゼーションのためPyannoteを利用し、Hugging Faceアクセストークンが必要。

## 実行条件

- Python環境が必要。READMEは依存関係の衝突を避けるため仮想環境の利用を推奨している。リサイズを使う場合はPyannote用のHugging Faceアクセストークンが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`pip install clipsai`、`pip install whisperx@git+https://github.com/m-bain/whisperx.git`を実行し、libmagicとffmpegをインストールする。`Transcriber`で動画を文字起こしし、`ClipFinder.find_clips`に渡してクリップの開始・終了時刻を取得する。リサイズは`resize`に動画パス、Pyannoteトークン、`aspect_ratio=(9, 16)`を指定する。

## 変更履歴

- 2026-12-05: 初回登録
