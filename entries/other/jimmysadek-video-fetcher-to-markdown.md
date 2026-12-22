---
name: "Video Fetcher to Markdown"
genre: "other"
url: "https://github.com/JimmySadek/video-fetcher-to-markdown"
repo: "JimmySadek/video-fetcher-to-markdown"
license: "MIT"
stars: 562
language: "Python"
created: "2026-03-04"
updated: "2026-12-07"
forks: 51
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 16
size_kb: 3927
archived: false
flags: ["unverified"]
risk_notes: "Instagram、TikTok、X、Vimeo、Facebook、字幕のないYouTube動画、ローカルファイルなどの文字起こしにはWhisper等が必要とREADMEにありますが、個別サイトや実行環境ごとの利用条件・実用性はこの資料だけでは確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:28:42.670852+00:00"
---

# Video Fetcher to Markdown

## 出来ること

- READMEによると、動画リンクから文字起こし、投稿者情報、説明、チャプター、言語、出典情報を含むMarkdownノートを作成します。字幕が取得できるYouTube動画ではメディアをダウンロードせず字幕を取得し、画面上の情報が必要な場合は別スクリプトでフレームを抽出できます。Instagram、TikTok、X、Vimeo、Facebookなどやローカルファイルは、Whisperを使ってローカル環境で文字起こしすると説明されています。

## 目的・背景

- READMEでは、文字起こしだけでなく、動画URL、投稿者、取得日、言語、説明、チャプターなどを一つの記録にまとめ、Obsidian等で検索・利用できるようにする目的が説明されています。

## 依存関係

- READMEの手順ではPython仮想環境を作成し、requirements.txtから依存パッケージをインストールします。yt-dlpは説明・チャプター・再生時間・投稿日などの取得に任意で使われます。他の動画サイト向けにはffmpeg、yt-dlp、Whisperツールが必要とされています。

## 実行条件

- READMEは字幕取得についてPython 3.8〜3.14をサポートし、現在の任意のyt-dlpリリースにはPython 3.10以降を推奨しています。Windows PowerShell向けの仮想環境作成・依存関係インストール例と、YouTube URLを指定してスクリプトを実行する例が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`npx skills add JimmySadek/video-fetcher-to-markdown`でskillを追加します。リポジトリから利用する場合は、Python仮想環境を作成し、`python -m pip install -r requirements.txt`を実行してから、`python scripts/fetch_transcript.py "https://youtu.be/VIDEO_ID"`の形式でURLを渡します。READMEにはWindows PowerShell向けの具体的なコマンドも掲載されています。

## 変更履歴

- 2026-12-22: 初回登録
