---
name: "miditoolkit"
genre: "other"
url: "https://github.com/YatingMusic/miditoolkit"
repo: "YatingMusic/miditoolkit"
license: "MIT"
stars: 285
language: "Python"
created: "2020-02-03"
updated: "2024-06-10"
forks: 39
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2780
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:07:46.390080+00:00"
---

# miditoolkit

## 出来ること

- 公式READMEでは、MIDIのテンポ・拍子・調号・歌詞・マーカー、楽器イベント、コントロールチェンジ、ピッチベンドの読み書きや編集に対応すると説明されている。MIDIノートからpiano-rollへの変換、piano-rollからノートへの変換、chromagram、可視化機能も挙げられている。時間単位は秒ではなくMIDIのticks。

## 目的・背景

- MIDIファイルを扱うPythonパッケージ。READMEによると、低レベル処理にmidoを使い、pretty_midiに似た使い方と主要機能を持つ。秒単位で扱う用途（例として音楽 transcription）ではpretty_midiの方が適する場合があり、MIDIや記号音楽をticks単位で扱う用途向けと説明されている。

## 依存関係

- READMEではmidoを使うと記載されている。その他の依存関係は添付されたREADME本文から確認できない。

## 実行条件

- READMEのバッジにはPython 3.7+とある。OSの対応条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール手順: `pip install miditoolkit`。使用例は `from miditoolkit import MidiFile` と `from miditoolkit.midi.utils import example_midi_file` を読み込み、`MidiFile(example_midi_file())` でMIDIを開く。

## 変更履歴

- 2026-12-22: 初回登録
