---
name: "Haas Dictation"
genre: "other"
url: "https://github.com/foxn2000/haas-dictation"
repo: "foxn2000/haas-dictation"
license: "MIT"
stars: 8
language: "Rust"
created: "2026-11-30"
updated: "2026-11-30"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4379
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/gosrum/status/2128301490326708558"]
fetched_at: "2026-12-04T02:26:14.664695+00:00"
---

# Haas Dictation

## 出来ること

- Haas-ja-v1.0のGGUFを使った端末内音声認識、録音中のライブ表示、ショートカットからの録音と認識結果の貼り付け、音声ファイルからの文字起こしに対応。カスタム語彙や、任意のLLMによる部分校正・文章の再構築、履歴管理も備えます。README記載の実測例では、Apple M5 MaxでQ8_0モデルが6.7秒の音声を約0.1秒で認識したとされています。

## 目的・背景

- READMEによると、Handyをフォークし、認識エンジンをspeech.cppに置き換えてUIを作り直したmacOS用アプリです。

## 依存関係

- ソースからのビルドにはXcode Command Line Tools、Rust stable、Bun、CMakeが必要です。サブモジュールspeech.cppを含めてクローンし、bun install後にbun run tauri build --bundles appを実行します。

## 実行条件

- macOS 26以降、Appleシリコンが必要です。初回セットアップでマイク、アクセシビリティ許可、音声モデルを準備します。モデルはHugging Faceから取得し、SHA-256を検証するとREADMEに記載されています。LLM書き換えを使う場合、文字起こし本文は選択したプロバイダに送信されます。

対応言語: 音声認識の入力言語は日本語のみ。その他の機能について対応言語の記載は確認できません。（出典: https://github.com/foxn2000/haas-dictation）
日本語対応: 音声認識の入力に日本語のみ対応するとREADMEに記載されています。これは音声認識の入力言語についての記述です。（出典: https://github.com/foxn2000/haas-dictation）

## 最短手順

- READMEの手順では、git clone --recursive https://github.com/foxn2000/haas-dictationで取得し、bun install、bun run tauri build --bundles appの順に実行します。生成先はsrc-tauri/target/release/bundle/macos/Haas Dictation.appです。起動後、初回セットアップでマイクとアクセシビリティを許可し、音声モデルを取得します。

## 変更履歴

- 2026-12-04: 初回登録
