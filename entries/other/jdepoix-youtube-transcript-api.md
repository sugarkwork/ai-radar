---
name: "YouTube Transcript API"
genre: "other"
url: "https://github.com/jdepoix/youtube-transcript-api"
repo: "jdepoix/youtube-transcript-api"
stars: 8748
forks: 890
open_issues: 47
size_kb: 1959
language: "Python"
created: "2018-04-20"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 30
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135644325749100958"]
fetched_at: "2026-12-23T10:55:14.017729+00:00"
---

# YouTube Transcript API

## 出来ること

- READMEによると、YouTube動画の字幕を取得でき、自動生成字幕や字幕翻訳にも対応する。字幕はテキスト、開始時刻、長さを含む形式で取得できる。

## 目的・背景

- 動画の字幕をPythonアプリケーションやCLIで扱うためのライブラリ。READMEではヘッドレスブラウザーを必要としないと説明している。

## 依存関係

- Python用パッケージをpipでインストールする。詳細な依存パッケージは添付READMEでは確認できない。

## 実行条件

- Python環境と対象動画のIDが必要。fetchは既定で英語字幕を取得しようとする。Pythonの具体的な対応バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install youtube-transcript-api` を実行する。
2. `from youtube_transcript_api import YouTubeTranscriptApi` を読み込む。
3. `ytt_api = YouTubeTranscriptApi()` を作成する。
4. `ytt_api.fetch(video_id)` に動画IDを渡す。言語を指定する場合は `ytt_api.fetch(video_id, languages=['de', 'en'])` を使う。
5. 各字幕の `snippet.text` を読むか、取得結果の `to_raw_data()` で辞書のリストに変換する。

## 変更履歴

- 2026-12-23: 初回登録
