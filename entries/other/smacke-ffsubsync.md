---
name: "FFsubsync"
genre: "other"
url: "https://github.com/smacke/ffsubsync"
repo: "smacke/ffsubsync"
stars: 8011
forks: 333
open_issues: 81
size_kb: 4234
language: "Python"
created: "2019-02-24"
updated: "2026-07-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2138945834335309893"]
fetched_at: "2027-01-02T10:55:12.631726+00:00"
---

# FFsubsync

## 出来ること

- 字幕を動画・音声、または別の同期済み字幕に合わせて同期します。READMEにはブラウザー版とコマンドライン版が案内されています。

## 目的・背景

- 字幕の開始位置やタイミングを動画に合わせるためのツールです。READMEでは言語に依存しない自動字幕同期と説明されています。

## 依存関係

- コマンドライン版はffmpegが必要です。READMEではPython 3.6以上に対応すると記載されています。ブラウザー版はPythonやffmpegのインストール不要とされています。

## 実行条件

- コマンドライン版は`pip install ffsubsync`で導入し、`ffs video.mp4 -i unsynchronized.srt -o synchronized.srt`の形式で実行します。WindowsではffmpegをPATHから呼び出せるようにする必要があります。動画・音声または同期済み字幕を参照として指定できます。ブラウザー版はローカルファイルをアップロードせずに処理するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ffmpegを用意して`pip install ffsubsync`を実行し、`ffs video.mp4 -i unsynchronized.srt -o synchronized.srt`で同期済み字幕を出力します。

## 変更履歴

- 2027-01-02: 初回登録
