---
name: "OpenStory"
genre: "video-gen"
url: "https://github.com/openstory-so/openstory"
repo: "openstory-so/openstory"
license: "MIT"
stars: 733
language: "TypeScript"
created: "2025-08-28"
updated: "2026-12-16"
forks: 124
open_issues: 97
commits_30d: 40
commit_cadence: "daily"
commits_90d: 100
size_kb: 93823
archived: false
flags: []
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121913600982053167"]
fetched_at: "2026-12-18T17:12:30.643203+00:00"
---

# OpenStory

## 出来ること

- 公式READMEによると、脚本や短い概要から映画を生成し、キャラクター参照シート、シーンごとの台詞音声とリップシンク、音楽を扱います。ショットごとのモデル切り替え、静止画・動画・音声・プロンプトのバージョン保存、ブラウザー再生とファイルのダウンロードにも対応すると説明されています。

## 目的・背景

- 自分のマシンで動かすオープンソースのAI映画制作スタジオとして公開されています。生成物はリポジトリ外の `~/openstory` に保存され、AIプロバイダーへ利用者が直接支払うとREADMEに記載されています。

## 依存関係

- README記載の前提ソフトはBun 1.3.9以上です。生成機能にはプロバイダーのAPIキーが必要です。falキーで脚本分解、静止画、動画、音楽を利用でき、音声にはElevenLabsキーが必要と説明されています。

## 実行条件

- READMEの起動手順は `git clone https://github.com/openstory-so/openstory.git`、`cd openstory`、`bun install`、`bun dev` です。`bun dev` が設定を書き込み、ローカルデータベースを作成してアプリを起動すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Bun 1.3.9以上を用意し、リポジトリをcloneして `bun install`、`bun dev` を実行します。アプリの設定画面または `bun setup` で利用するプロバイダーのキーを登録し、画面に脚本または短い概要を入力してスタイルを選び、Generateを押します。READMEでは生成前に価格が表示されると説明しています。

## 変更履歴

- 2026-12-18: 初回登録
