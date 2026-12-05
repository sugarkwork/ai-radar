---
name: "DashPlayer"
genre: "other"
url: "https://github.com/solidSpoon/DashPlayer"
repo: "solidSpoon/DashPlayer"
license: "AGPL-3.0"
stars: 4685
language: "TypeScript"
created: "2022-11-27"
updated: "2026-11-22"
forks: 347
open_issues: 61
commits_30d: 77
commit_cadence: "daily"
commits_90d: 100
size_kb: 24264
archived: false
flags: ["unverified"]
risk_notes: "AI機能（字幕翻訳、単語検索、整句学習）にはOpenAI APIの設定が必要。作者は字幕生成にParakeet v3のローカルモデルを使用すると説明しているが、READMEには対応言語の範囲が示されていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119740531668553931"]
fetched_at: "2026-11-24T10:17:21.386944+00:00"
---

# DashPlayer

> 出典の確認日時: 2026-11-24 10:16 UTC ～ 2026-11-24 10:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 英語学習向けのローカル動画プレイヤー。英語・中国語字幕の表示切替、字幕単位の移動やリピート、字幕翻訳、単語検索、AIによる文の解説、語彙復習用クリップの作成ができるとREADMEに記載されています。内蔵のローカル音声認識モデルで字幕を生成する機能も説明されています。

## 目的・背景

- 作者は、興味のある知識を英語で学ぶために、英語動画を使った学習用プレイヤーとして開発したと説明しています。

## 依存関係

- 字幕生成では、設定画面からParakeet v3のローカル音声認識モデルをダウンロードして使うとREADMEに記載されています。字幕翻訳、単語検索、文の学習機能にはOpenAI APIの設定が必要です。

## 実行条件

- Windows、macOS、Linux向けの配布物が案内されています。LinuxではAppImageのほか、Debian/Ubuntu系向けのdeb、Fedora/RHEL/openSUSE系向けのrpmが記載されています。READMEはアプリが未署名で、OSの警告が出る場合があると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのLatest ReleaseからOSに合う配布物を入手してインストールします。アプリでローカル動画または動画フォルダーを開きます。字幕がない場合は設定画面からParakeet v3をダウンロードし、字幕を生成できます。AI機能を使う場合はOpenAI APIを設定します。

## 変更履歴

- 2026-12-05: 初回登録
