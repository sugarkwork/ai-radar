---
name: "PastePlus"
genre: "other"
url: "https://github.com/k7airos/PastePlus"
repo: "k7airos/PastePlus"
license: "GPL-3.0"
stars: 246
forks: 21
open_issues: 5
size_kb: 6494
language: "Swift"
created: "2026-12-03"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135028953903780252"]
fetched_at: "2026-12-22T06:05:19.014098+00:00"
---

# PastePlus

## 出来ること

- クリップボード履歴、スクリーンショットと注釈、スクロールキャプチャ、範囲録画（MP4/GIF、システム音声とマイクのミックス、Auto-Zoom）、画面へのピン留め、コラージュ、ローカルTodo・QR機能を備えるとREADMEに記載。

## 目的・背景

- クリップボード、キャプチャ、録画などの作業を一つのネイティブアプリにまとめることを掲げる。READMEはローカル優先の保存とElectron不使用も説明している。機能・効果の説明は作者による記載で、独立した実機検証ではない。

## 依存関係

- READMEによると、macOS版はSwift 6、Windows版はC# / WinUI 3 Native AOTで実装。Windows版は.NETランタイム不要の自己完結型とされる。

## 実行条件

- README記載の対象はmacOS 14以降・Apple Silicon、およびWindows 10/11 x64。macOSでは初回起動時にアクセシビリティ権限（直接貼り付け・キー表示）と画面収録権限（キャプチャ・録画）が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSではターミナルで `brew tap k7airos/tap && brew trust k7airos/tap && brew install --cask pasteplus` を実行する。Windows向けにはREADMEに `winget install k7airos.PastePlus` とあるが、掲載時点でパッケージ登録はレビュー待ちと記載されている。

## 変更履歴

- 2026-12-22: 初回登録
