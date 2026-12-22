---
name: "pyFluidSynth"
genre: "other"
url: "https://github.com/amberwhitehead/pyfluidsynth"
repo: "amberwhitehead/pyfluidsynth"
license: "LGPL-2.1"
stars: 255
language: "Python"
created: "2015-02-13"
updated: "2026-12-07"
forks: 63
open_issues: 4
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 716
archived: false
flags: ["unverified"]
risk_notes: "READMEは、FluidSynthの全機能がPythonにバインドされているわけではなく、誤った呼び出しでクラッシュする場合があると説明しています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:15:06.655621+00:00"
---

# pyFluidSynth

## 出来ること

- FluidSynthのPythonバインディングです。SoundFont（通常SF2ファイル）を読み込み、音色を選び、MIDIのノートオン・ノートオフを送って音を生成できます。FluidSynthに音声出力を任せる方法と、`get_samples()`で音声サンプルを取得して自分で出力する方法がREADMEに示されています。

## 目的・背景

- READMEによると、FluidSynthはMIDIシンセサイザーのように動作するソフトウェア音源で、pyFluidSynthはその操作用Pythonバインディングです。

## 依存関係

- FluidSynth 2.0.0以降が必要です。NumPyは一部機能で任意、PyAudioは音声出力例で使用され、`pyfluidsynth[pyaudio]`としてインストールする方法もREADMEにあります。

## 実行条件

- READMEにはFluidSynthのWindows、Android向けリリース、およびmacOS、Linux向け配布物への案内があります。READMEはFluidSynthが主要なプラットフォームで動作すると述べています。サンプルのSoundFontファイル（例では`example.sf2`）も必要です。PyAudioを使うサンプルはPython 3.10以降を指定しています。この指定がパッケージ全体に適用されるかはREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`pip install pyfluidsynth`で導入し、Pythonで`fluidsynth.Synth()`を作成して`start()`を呼び、`sfload("example.sf2")`でSoundFontを読み込み、`program_select()`で音色を選んでから`noteon()`と`noteoff()`で音を鳴らす流れです。利用後は`delete()`を呼びます。これはREADMEの掲載手順であり、ここで実機動作を検証したものではありません。

## 変更履歴

- 2026-12-22: 初回登録
