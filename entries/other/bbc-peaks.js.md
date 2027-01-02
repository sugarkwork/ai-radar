---
name: "Peaks.js"
genre: "other"
url: "https://github.com/bbc/peaks.js"
repo: "bbc/peaks.js"
license: "LGPL-3.0"
stars: 3420
language: "JavaScript"
created: "2013-10-14"
updated: "2026-12-31"
forks: 291
open_issues: 91
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 99860
archived: false
flags: ["unverified"]
risk_notes: "READMEには、継続開発は https://codeberg.org/chrisn/peaks.js に移ったと記載されています。ここでは指定されたBBCリポジトリのREADMEだけを確認しており、移行先の状態や対象リポジトリの現行性は確認していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2138949970967613666"]
fetched_at: "2027-01-01T23:19:26.755568+00:00"
---

# Peaks.js

## 出来ること

- ブラウザー上で音声波形を表示し、ズーム、スクロール、ポイントまたは区間マーカーの作成ができます。モノラル、ステレオ、マルチチャンネルの表示に対応するとREADMEに記載されています。

## 目的・背景

- 音声・動画コンテンツの波形表示と操作をWebページに組み込むためのクライアント側JavaScriptコンポーネントです。

## 依存関係

- npmで利用する場合、READMEはKonvaとwaveform-dataをpeer dependencyとして別途インストールするよう案内しています。

## 実行条件

- HTMLページに波形表示用の空のdiv要素とaudioまたはvideoのメディア要素を用意します。ブラウザー内で波形データを作る方法にはWeb Audio APIの対応が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm利用時は `npm install --save peaks.js`、`npm install --save konva`、`npm install --save waveform-data` を実行し、ページに表示領域とメディア要素を用意して `Peaks.init()` を呼び出します。長い音声向けには、READMEはaudiowaveformで事前計算したデータを渡す方法を案内しています。例として `audiowaveform -i sample.mp3 -o sample.dat -b 8` を示し、生成データを `dataUri` に指定します。

## 変更履歴

- 2027-01-02: 初回登録
