---
name: "Chat Downloader"
genre: "other"
url: "https://github.com/xenova/chat-downloader"
repo: "xenova/chat-downloader"
license: "MIT"
stars: 1203
language: "Python"
created: "2020-07-24"
updated: "2025-11-05"
forks: 166
open_issues: 80
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4202
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:10:04.465104+00:00"
---

# Chat Downloader

## 出来ること

- ライブ配信、動画、クリップ、過去の配信からチャットメッセージを取得できます。READMEではYouTube、Twitch、Zoomを対応サイトとして挙げ、Facebookは開発中としています。取得したメッセージはJSONオブジェクトとして扱え、投稿時刻などのフィールドを含む例が掲載されています。

## 目的・背景

- 長時間の配信から盛り上がった場面を探すための構成例で、投稿者はチャット取得を信号収集の一段階として紹介しています。このリポジトリが行うのはチャット取得であり、投稿者が挙げる他の検出・ランキング機能を提供するものではありません。

## 依存関係

- READMEに具体的な依存パッケージの一覧はありません。PyPIからpipでインストールする方法と、Gitから取得してインストールする方法が記載されています。

## 実行条件

- READMEの導入手順はPythonのpipまたはGitとPythonを使用します。CLIの例ではYouTube動画URLを指定し、取得したチャットをJSONファイルに保存します。READMEには認証不要との記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPIから `pip install chat-downloader` でインストールし、`chat_downloader https://www.youtube.com/watch?v=jfKfPfyJRdk --output chat.json` の形式で実行します。Pythonからは `ChatDownloader().get_chat(url)` でチャットを取得し、返されたジェネレーターを反復できます。

## 変更履歴

- 2026-12-27: 初回登録
