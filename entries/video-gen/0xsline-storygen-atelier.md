---
name: "StoryGen Atelier"
genre: "video-gen"
url: "https://github.com/0xsline/StoryGen-Atelier"
repo: "0xsline/StoryGen-Atelier"
license: "Apache-2.0"
stars: 1072
language: "JavaScript"
created: "2025-12-03"
updated: "2026-12-16"
forks: 168
open_issues: 3
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 7
size_kb: 8399
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133415376314683645"]
fetched_at: "2026-12-25T10:14:01.840247+00:00"
---

# StoryGen Atelier

## 出来ること

- ストーリーボードの作成・編集、静止画プレビュー、個別ショットのレンダリング、MP4の組み立てに対応。画像生成や動画生成のプロバイダーを選択でき、任意で音声・音楽のミックスや字幕付き音声の生成も行える。

## 目的・背景

- ストーリーやショット一覧から映像を作成し、プロジェクトを保存・再開しながら編集、レンダリングするためのアプリ。

## 依存関係

- フロントエンドはReact、Vite、Mantine UI、バックエンドはNode.js（Express）とbetter-sqlite3。動画の結合にFFmpegを使用する。

## 実行条件

- Node.js 22以上、npm、ffmpegが必要。Veoの利用にはGoogle Cloud ProjectとVertex AI APIの有効化が必要。GeminiやMiniMaxのAPIキーは該当プロバイダー利用時に必要。ローカル計画にはOllamaを任意で利用できる。READMEは、アクセス制御のある環境で運用し、信頼できるローカルネットワーク内に置くよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 両パッケージに依存関係をインストールしてアプリを起動する。README記載のサンプルプロジェクトはAPIキーなしで開ける。手動モードでは2〜12行のショット記述とフレーム画像を用意し、各ショットをローカル静止画ホールドとして編集できる。生成プロバイダーを使う場合は、バックエンドの環境変数を設定してからショットを生成し、クリップをレンダリングして動画を組み立てる。

## 変更履歴

- 2026-12-25: 初回登録
