---
name: "@tonejs/midi"
genre: "other"
url: "https://github.com/Tonejs/Midi"
repo: "Tonejs/Midi"
license: "MIT"
stars: 1018
language: "TypeScript"
created: "2015-07-11"
updated: "2023-07-19"
forks: 140
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2836
archived: false
flags: ["unverified"]
risk_notes: "READMEに示された手順の実機での動作、実用性、再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:08:27.276060+00:00"
---

# @tonejs/midi

## 出来ること

- 公式READMEによると、JavaScriptでMIDIファイルを読み書きできる。読み込んだデータからトラック、ノート、コントロールチェンジ、チャンネル、楽器情報などを扱える。新規または既存のMIDIデータからノートやコントロールチェンジを追加し、MIDIデータを書き出す例も示されている。

## 目的・背景

- MIDIファイルの解析と作成をJavaScriptから扱うためのライブラリ。READMEでは解析・書き込みにmidi-fileを使用すると説明している。

## 依存関係

- READMEには解析・書き込みにmidi-fileを使用するとある。個別の依存バージョンや追加の実行時依存関係はREADME本文から確認できない。

## 実行条件

- READMEにはNode.js、TypeScript/ES6、ブラウザーでの読み込み例がある。Node.jsの具体的なバージョン要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `@tonejs/midi` をインストールする。Node.jsでは `const { Midi } = require('@tonejs/midi')`、TypeScript/ES6では `import { Midi } from '@tonejs/midi'` として読み込む。ブラウザーではREADME記載のunpkgスクリプトを読み込んで `new Midi()` を作成する。ブラウザーでファイルを読む例は `await Midi.fromUrl("path/to/midi.mid")`。Node.jsでバイナリを読む場合は `fs.readFileSync("test.mid")` の結果を `new Midi(midiData)` に渡す。新規作成例では `new Midi()`、`addTrack()`、`addNote()`、`toArray()` を使っている。これらはREADME記載の手順であり、実機での再現は未確認。

## 変更履歴

- 2026-12-22: 初回登録
