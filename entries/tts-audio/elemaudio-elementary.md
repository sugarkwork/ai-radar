---
name: "Elementary"
genre: "tts-audio"
url: "https://github.com/elemaudio/elementary"
repo: "elemaudio/elementary"
stars: 527
forks: 45
open_issues: 20
size_kb: 10638
language: "C"
created: "2023-01-09"
updated: "2026-01-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:16:48.075062+00:00"
---

# Elementary

## 出来ること

- JavaScriptで音声信号処理を宣言的に記述できる。アプリケーション状態に応じた音声処理の更新や、ブラウザー、音声プラグイン、組み込み機器向けの実装を想定している。

## 目的・背景

- JavaScript APIと音声エンジンを分離し、異なる実行環境でJavaScript側の記述を共有する設計。READMEでは動的な音声処理への対応を特徴として挙げている。

## 依存関係

- 基本パッケージは @elemaudio/core。Webアプリ向けには @elemaudio/web-renderer、Node.jsでの静的ファイル処理向けには @elemaudio/offline-renderer が案内されている。

## 実行条件

- 利用環境に応じてレンダラーを選ぶ。ネイティブ統合にはC++エンジンの統合ガイドがある。安定版の統合にはmainブランチとnpmのlatestを推奨。READMEに最低バージョンの指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- @elemaudio/coreで音声処理を定義し、Web用途では @elemaudio/web-renderer、静的ファイル処理では @elemaudio/offline-renderer を組み合わせる。試行には公式オンラインプレイグラウンドを利用できる。

## 変更履歴

- 2026-12-25: 初回登録
