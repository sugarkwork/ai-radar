---
name: "pydub"
genre: "other"
url: "https://github.com/jiaaro/pydub"
repo: "jiaaro/pydub"
license: "MIT"
stars: 9813
language: "Python"
created: "2011-05-02"
updated: "2026-12-09"
forks: 1161
open_issues: 457
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 36868
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Y0urDumble/status/2125972904550523072"]
fetched_at: "2026-12-31T21:02:54.807215+00:00"
---

# pydub

## 出来ること

- 公式READMEには、WAVやMP3などの音声読み込み、ミリ秒単位の切り出し、音量変更、連結、クロスフェード、フェード、繰り返し、音声ファイルへの書き出し例がある。対応形式はffmpegまたはlibavが扱える形式に依存する。

## 目的・背景

- 音声をPythonから操作するライブラリ。READMEはAudioSegmentを使った編集例と書き出し例を示している。

## 依存関係

- READMEによると、WAVの読み書きはpydubとaudioop-ltsで可能。WAV以外の形式にはffmpegまたはlibavが必要。

## 実行条件

- READMEにはpipによるインストール手順と、macOS・Linux・Windowsでffmpegまたはlibavを用意する手順が記載されている。Pythonの対応バージョンや各環境での動作確認結果は、提示されたREADME本文では特定されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例では `from pydub import AudioSegment` で読み込み、`AudioSegment.from_mp3("input.mp3")` などで音声を開く。切り出しはミリ秒単位で行い、`fade_in()` や `fade_out()` でフェードを適用し、`export("output.mp3", format="mp3")` で保存する。非WAV形式の読み書きにはffmpegまたはlibavが必要。

## 変更履歴

- 2026-12-31: 初回登録
