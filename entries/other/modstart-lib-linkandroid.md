---
name: "LinkAndroid"
genre: "other"
url: "https://github.com/modstart-lib/linkandroid"
repo: "modstart-lib/linkandroid"
license: "Apache-2.0"
stars: 2895
language: "TypeScript"
created: "2024-09-17"
updated: "2026-12-17"
forks: 261
open_issues: 15
commits_30d: 27
commit_cadence: "daily"
commits_90d: 44
size_kb: 56251
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122216848968069296"]
fetched_at: "2026-12-21T16:47:01.113176+00:00"
---

# LinkAndroid

## 出来ること

- 公式READMEによると、LinkAndroidはadb経由でAndroid端末をデスクトップに接続するElectronアプリ。USB、QRコードや6桁コードによるペアリング、IP直結、mDNS接続を説明している。接続後はscrcpyによる画面表示とマウス・キーボード操作、スクリーンショット、MP4/GIF録画、ファイル転送、APKを使ったアプリ導入、ADBシェルを利用できる。Pythonタスク、複数端末での実行、HTTP APIとCLIからのタスク実行についても記載がある。これらはREADMEの説明で、実機での独立検証結果ではない。

## 目的・背景

- Android端末をPCに接続し、画面操作や端末管理、反復作業の自動化を一つのデスクトップアプリから扱うことを目的としている。READMEは、端末通信にadb、画面表示にscrcpy、録画にffmpeg、Pythonタスクに内蔵環境を使うと説明している。

## 依存関係

- READMEでは、配布インストーラーにadb、scrcpy、ffmpeg、タスク用Python環境が含まれ、platform-toolsの別途導入は不要と説明している。ローカル開発ではNode.js 24が必要で、README上では24のみでテストしたとされる。

## 実行条件

- READMEはWindows、macOS、Linux向けの配布を案内している。USB接続には端末の開発者オプションでUSBデバッグを有効にして、接続時の許可操作が必要。QRコード・ペアリングコード接続はAndroid 11以上かつ同一LANが前提で、ペアリングコードは60秒以内に入力する。IP直結には端末側の無線デバッグが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUSB接続手順: インストーラーを入手して起動し、Android端末で「開発者オプション → USBデバッグ」を有効にする。USBケーブルでPCにつなぎ、端末に表示される許可を承認する。アプリの「デバイス」ページに端末カードが表示されたら、カードの投屏アイコンを押す。READMEでは端末画面を別ウィンドウに表示し、マウスとキーボードで操作できるとしている。

## 変更履歴

- 2026-12-22: 初回登録
