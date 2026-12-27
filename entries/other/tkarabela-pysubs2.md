---
name: "pysubs2"
genre: "other"
url: "https://github.com/tkarabela/pysubs2"
repo: "tkarabela/pysubs2"
license: "MIT"
stars: 472
language: "Python"
created: "2014-08-06"
updated: "2026-11-10"
forks: 71
open_issues: 20
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 3087
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124457885149049036"]
fetched_at: "2026-12-27T01:22:21.812487+00:00"
---

# pysubs2

## 出来ること

- Pythonライブラリとして字幕ファイルを編集し、SubStation Alpha (ASS)、SubRip (SRT)、MicroDVD、MPL2、TMP、WebVTT、TTML、SAMI、およびOpenAI Whisper captionsを扱う。小規模なCLIツールで一括変換と字幕タイミングの調整もできる。

## 目的・背景

- 実際に見つかる字幕ファイルの不規則な構文も扱える、実用的で堅牢な処理を目指す。内部ではASSに基づく表現へ変換する。ASSで表現できない字幕機能や放送・制作向け字幕形式は主な目標ではないとREADMEに記載されている。

## 依存関係

- READMEによるとライブラリ本体はpure Pythonで、追加依存関係はない。

## 実行条件

- Pythonが必要。READMEにはPyPIの対応Pythonバージョンを示すバッジがあるが、提示されたREADME本文から具体的なバージョン範囲は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `pip install pysubs2` の後、`pysubs2.load("my_subtitles.ass", encoding="utf-8")` で読み込み、`subs.shift(s=2.5)` で時間をずらし、各行のテキストを編集して `subs.save("my_subtitles_edited.ass")` で保存する。CLI例は `pysubs2 --shift 0.3s *.srt` と `pysubs2 --to srt *.ass`。

## 変更履歴

- 2026-12-27: 初回登録
