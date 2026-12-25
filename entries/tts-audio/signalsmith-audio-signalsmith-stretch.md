---
name: "Signalsmith Stretch"
genre: "tts-audio"
url: "https://github.com/Signalsmith-Audio/signalsmith-stretch"
repo: "Signalsmith-Audio/signalsmith-stretch"
stars: 624
forks: 75
open_issues: 16
size_kb: 813
language: "JavaScript"
created: "2022-11-25"
updated: "2026-10-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:16:59.881404+00:00"
---

# Signalsmith Stretch

## 出来ること

- 音声のピッチ変更、時間伸縮、フォルマント補正に対応するC++11ライブラリ。独自の周波数マップも設定できる。READMEでは複数オクターブのピッチ変更が可能と説明し、時間伸縮は0.75〜1.5倍程度を推奨している。

## 目的・背景

- 音声処理アプリにピッチ変更と時間伸縮を組み込むためのライブラリ。READMEはADC22のピッチシフター解説を実装の背景として挙げている。

## 依存関係

- FFTなどにSignalsmith Linearを使用する。高速FFT向けにAccelerate、IPP、PFFFT関連のコンパイルフラグとCMakeオプションがある。

## 実行条件

- C++11環境を使用する。READMEによると主にmacOSのAppleClangとWindowsのMSVCでテストされている。Apple Clang 16.0.0では誤ったSIMDコードが生成されるため、fast-mathに制限がある。処理負荷が高く、最適化ビルドが推奨される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. signalsmith-stretch.hをインクルードし、signalsmith::stretch::SignalsmithStretch<float>を生成する。2. presetDefault(channels, sampleRate)で設定する。3. 必要ならsetTransposeSemitones(12)で1オクターブ上げる。4. 入出力に別々のバッファを用意し、process(inputBuffers, inputSamples, outputBuffers, outputSamples)を呼ぶ。5. 時間伸縮では入出力サンプル数の比率が目標値になるよう管理し、固定長音声ではseek、入力末尾への無音追加、flushで遅延分を扱う。

## 変更履歴

- 2026-12-25: 初回登録
