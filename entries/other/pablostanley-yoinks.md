---
name: "yoinks"
genre: "other"
url: "https://github.com/pablostanley/yoinks"
repo: "pablostanley/yoinks"
license: "MIT"
stars: 7543
language: "TypeScript"
created: "2026-07-16"
updated: "2026-07-17"
forks: 616
open_issues: 46
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 342
archived: false
flags: ["unverified"]
risk_notes: "投稿者の「1,800以上のサイト対応」などの説明は独立検証されていない。READMEでは、初回にyt-dlpを取得し、既存のyt-dlpがあればそれを利用、ffmpegはPATH上のものまたは同梱のffmpeg-staticを使用すると説明されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124150087479886020"]
fetched_at: "2026-12-26T13:49:17.958205+00:00"
---

# yoinks

## 出来ること

- READMEによると、YouTube、X/Twitter、Instagram、Threads、TikTokなどのURLから動画を取得でき、フォーマット選択画面で解像度または音声のみのMP3を選べます。ターミナル画面では矢印キー、j/k、数字キー、マウスで選択でき、完了時に保存先のパスを表示します。既定の保存先は `~/Downloads` です。対応サイト数などの範囲はREADMEの記載で、独立検証されていません。

## 目的・背景

- READMEは、ポップアップや偽のダウンロードボタン、別ページへのリダイレクトがあるダウンロードサイトを使わず、ターミナルから動画を個人保存する用途を説明しています。作者は、保存する権利のあるコンテンツだけをダウンロードするよう注意しています。

## 依存関係

- READMEではyt-dlpを利用すると説明しています。初回実行時にスタンドアロン版を `~/.yoinks/bin` に取得し、すでにyt-dlpがインストールされていればそれを利用します。高解像度ストリームの結合やMP3抽出に必要なffmpegはPATHから探し、見つからない場合は `ffmpeg-static` を利用します。ターミナルUIにはInkを使用します。

## 実行条件

- README記載の必要条件はNode.js 18以上です。`npm install -g yoinks` でインストールするか、`npx yoinks` で実行できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`npx yoinks` を実行してURLを入力し、フォーマット選択画面で解像度またはMP3を選び、Enterを押すことです。URLを引数に渡す場合は `yoinks <URL>` を実行します。ファイルは既定で `~/Downloads` に保存され、保存先のパスがターミナルに表示されます。

## 変更履歴

- 2026-12-26: 初回登録
