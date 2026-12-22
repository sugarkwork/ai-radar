---
name: "python-soundfile"
genre: "other"
url: "https://github.com/bastibe/python-soundfile"
repo: "bastibe/python-soundfile"
license: "BSD-3-Clause"
stars: 881
language: "Python"
created: "2013-08-27"
updated: "2026-10-24"
forks: 141
open_issues: 151
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 5462
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:04:41.605061+00:00"
---

# python-soundfile

## 出来ること

- libsndfileを通じて、WAV、FLAC、OGG、MATなど対応形式の音声ファイルを読み書きできます。NumPy配列として音声データを扱います。長いファイルをブロック単位で処理する機能や、ファイル風オブジェクト・メモリ上のバイト列を扱う例もREADMEにあります。

## 目的・背景

- Pythonからlibsndfileの音声ファイル入出力機能を利用するためのモジュールです。CFFIを介してCライブラリを呼び出します。

## 依存関係

- PythonパッケージのCFFIとNumPy、およびlibsndfileに依存します。READMEによると、対応するWindows、macOS、Linux向けの通常のpipインストールではlibsndfileも導入されます。ソース配布物を使う場合は、別途libsndfileの導入が必要です。

## 実行条件

- READMEはCPython 2.6以降、3.xおよびPyPy 2.0以降でのCFFI対応に言及しています。現行Python版の詳細な対応範囲はREADME本文からは確定できません。通常のpip導入でlibsndfileが同梱される対象はWindows 64/32/ARM64、macOS Intel/ARM、Linux 64/AARCH64と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法で導入し、次のように読み込んだ音声を別形式で保存できます。

```python
import soundfile as sf

data, samplerate = sf.read('existing_file.wav')
sf.write('new_file.flac', data, samplerate)
```

この手順はREADMEに掲載された例で、ここでは実機での動作確認をしていません。

## 変更履歴

- 2026-12-22: 初回登録
