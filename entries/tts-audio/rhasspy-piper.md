---
name: "Piper"
genre: "tts-audio"
url: "https://github.com/rhasspy/piper"
repo: "rhasspy/piper"
license: "MIT"
stars: 11358
language: "C++"
created: "2023-01-10"
updated: "2025-08-26"
forks: 1145
open_issues: 418
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 218456
archived: true
flags: ["unverified"]
risk_notes: "このrhasspy/piperリポジトリは2025-10-06にアーカイブ済みで、開発先はOHF-Voice/piper1-gplと案内されている。ここでは対象リポジトリの記載のみを扱い、後継リポジトリの仕様は転用していない。音声モデルごとの利用条件は各モデルの情報を確認する必要がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137188501187690951"]
fetched_at: "2026-12-27T23:36:07+00:00"
---

# Piper

## 出来ること

- ローカルでテキストから音声を合成するTTSシステム。投稿では音声認識も含む音声AIプロジェクト群の一つとして紹介されているが、Piperの公式リポジトリが説明する機能はTTS。

## 目的・背景

- 公式リポジトリはPiperを「A fast, local neural text to speech system」と説明している。READMEには音声モデルを取得し、テキストを標準入力から渡してWAVを出力する手順がある。

## 依存関係

- READMEでは実行にPiper本体と音声モデル（`.onnx`および対応する`.onnx.json`）を使う。詳細な依存パッケージや環境別の条件は、この確認で読めたREADME本文からは確定できない。

## 実行条件

- 公式リポジトリの案内ではローカル実行を想定している。対応OS・ハードウェア要件は確認できた資料から確定できない。リポジトリはアーカイブ済み。

対応言語: 音声一覧（VOICES.md）には複数言語のモデルが掲載されている。対応範囲は掲載音声モデルに依存する。（出典: https://github.com/rhasspy/piper/blob/master/VOICES.md）
日本語対応: 対象リポジトリのVOICES.mdで日本語音声モデルの掲載を確認できず。これは日本語非対応の根拠にはならず、対応状況はこの資料だけでは不明。（出典: https://github.com/rhasspy/piper/blob/master/VOICES.md）

## 最短手順

- 1. 音声モデルと対応する設定ファイルを用意する。2. テキストを標準入力でPiperに渡し、モデルを指定して出力先WAVを指定する。例: `echo 'Welcome to the world of speech synthesis!' | ./piper --model en_US-lessac-medium.onnx --output_file welcome.wav`。

## 変更履歴

- 2026-12-27: 初回登録
