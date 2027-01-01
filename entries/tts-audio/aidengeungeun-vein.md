---
name: "Vein"
genre: "tts-audio"
url: "https://github.com/AidenGeunGeun/Vein"
repo: "AidenGeunGeun/Vein"
license: "MIT"
stars: 120
language: "Metal"
created: "2026-12-26"
updated: "2027-01-01"
forks: 7
open_issues: 28
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6721
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「55分を10秒」はM4 Proでの測定としてREADMEにも記載されているが、READMEのベンチマーク手順・条件をこの候補資料だけでは確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138874107735236853"]
fetched_at: "2027-01-01T13:10:58.654728+00:00"
---

# Vein

## 出来ること

- 音声・動画の文字起こし、システム音声とマイクの録音、録音内容の検索、タイムスタンプからの再生に対応する。字幕をSRT/VTT、単語・文の時刻をJSONで出力できる。ライブ文字起こし、話者ラベル、要約はない。

## 目的・背景

- 講義、通話、ボイスメモなどの録音を、読み・検索・音声再生ができるテキストにするMac用アプリ。文字起こしは段落ごとの時刻付きMarkdownとして`~/Vein`に保存される。

## 依存関係

- アプリとエンジンはBlood、GPUカーネルはMetalで実装。初回起動時に3.8〜4.2 GBのモデルをダウンロードする。アプリ本体にPythonは含まれない。

## 実行条件

- Apple Silicon搭載Mac、macOS 26以降、空きディスク容量7 GBが必要。8 GBメモリのMacでは文字起こし中に他のアプリが遅くなる場合がある。録音にはシステム音声・マイクの権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのlatest releaseから`Vein.dmg`を取得してApplicationsへドラッグするか、`brew install --cask aidengeungeun/tap/vein`を実行。初回起動時にモデルをダウンロードする。

## 変更履歴

- 2027-01-01: 初回登録
