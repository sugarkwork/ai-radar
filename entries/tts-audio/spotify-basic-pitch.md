---
name: "Spotify Basic Pitch"
genre: "tts-audio"
url: "https://github.com/spotify/basic-pitch"
repo: "spotify/basic-pitch"
license: "Apache-2.0"
stars: 6264
language: "Python"
created: "2022-05-03"
updated: "2025-11-13"
forks: 592
open_issues: 72
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 289341
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2133979103867064342"]
fetched_at: "2026-12-19T02:23:28.210535+00:00"
---

# Spotify Basic Pitch

## 出来ること

- 公式READMEによると、Basic Pitchは軽量なニューラルネットワークを使う自動音楽採譜（AMT）用Pythonライブラリ。互換性のある音声ファイルから、ピッチベンドを含むMIDIを生成する。ポリフォニック楽器に対応し、楽器を問わない設計だが、READMEは一度に1つの楽器を含む音源で最もよく動作すると説明している。これらはREADMEの機能説明であり、ここでは独立実測していない。

## 目的・背景

- SpotifyのAudio Intelligence Labが開発したライブラリ。READMEはICASSP 2022の研究発表と関連付けている。また、論文発表後にBasic Pitchを改良したため、研究で利用する場合は使用したコードの版を引用するよう勧めている。

## 依存関係

- READMEにはTensorFlow、CoreML、TensorFlowLite、ONNXのモデル実行形式と、環境に応じた既定実行形式の説明がある。TensorFlowは既定では依存関係としてインストールされず、Python 3.11以上の場合を除くと記載。TensorFlowを追加する場合は `pip install basic-pitch[tf]` を使う。入力形式はREADME記載のlibrosaバージョンが扱える音声形式に依存する。

## 実行条件

- README記載の対応OSはmacOS、Windows、Ubuntu。対応Pythonは3.7〜3.11。Mac M1ではPython 3.10のみサポートするとREADMEに記載。音声入力はモノラルのみで、ステレオ入力は予測時にモノラルへダウンミックスされる。対応コーデックの例はMP3、OGG、WAV、FLAC、M4A。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI手順は、まず `pip install basic-pitch` でインストールし、`basic-pitch <出力ディレクトリ> <入力音声ファイル>` を実行する。複数ファイルは入力パスを追加して指定できる。追加出力には `--sonify-midi`（MIDIのWAVレンダリング）、`--save-model-outputs`（NPZ）、`--save-note-events`（CSV）がある。

## 変更履歴

- 2026-12-19: 初回登録
