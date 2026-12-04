---
name: "VictorLoad"
genre: "other"
url: "https://github.com/Victor-Go/VictorLoad"
repo: "Victor-Go/VictorLoad"
license: "MIT"
language: "JavaScript"
archived: false
stars: 125
forks: 8
open_issues: 0
size_kb: 1010
created: "2026-11-07"
updated: "2026-11-28"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/fhwofjow51260/status/2120130251435000173"]
fetched_at: "2026-11-28T18:37:19.217459+00:00"
---

# VictorLoad

## 出来ること

- Chrome拡張機能として、YouTube・X（Twitter）・Bilibili上の動画を検出し、品質を選んで保存する。YouTubeは最大1080pで音声と映像を1つのMP4にできると説明されている。Xでは投稿動画の各品質、GIF、画像を扱い、Bilibiliでは利用可能なMP4品質を選べる。ほかのサイトでは再生中に検出したHLS（.m3u8）、MP4/WebM、画像を一覧表示し、複数選択や一括ダウンロードができる。HLSはセグメントを結合してMP4として保存し、AES-128に対応するとREADMEに記載。YouTubeの4Kは通常の単一ファイル保存では対象外で、設定によってVP9/AV1の4Kを音声・映像別ファイルで保存する方法が説明されている。

## 目的・背景

- ページ上で読み込まれたメディアをサイドパネルまたはポップアップに一覧表示し、外部サイトへURLを貼り付けずに保存するための拡張機能。

## 依存関係

- READMEに記載された対応ブラウザーはChrome 116以降、Edge 116以降、およびBrave、Vivaldi、OperaなどのChromium系ブラウザー。

## 実行条件

- リリースZIPを展開し、manifest.jsonを含むフォルダーをブラウザーの拡張機能管理画面で「Load unpacked」として読み込む。Chrome/Edgeでは開発者モードを有効にする。YouTubeは再生を数秒行ってから品質を選ぶ手順が記載されている。

対応言語: READMEが明記するUI言語は英語、フランス語、簡体字中国語、繁体字中国語。ブラウザー言語に応じてこれらを自動選択し、その他の言語設定では英語にフォールバックする。（出典: https://github.com/Victor-Go/VictorLoad）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 最新リリースのZIPを展開し、ChromeまたはEdgeの拡張機能管理画面で開発者モードを有効にして、manifest.jsonを含むフォルダーを読み込む。動画または画像があるページを開き、VictorLoadのアイコンから一覧を表示し、品質を選択してDownloadを押す。YouTubeでは先に動画を数秒再生する。

## 変更履歴

- 2026-12-04: 初回登録
