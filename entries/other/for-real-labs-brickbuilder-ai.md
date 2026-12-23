---
name: "BrickBuilder AI"
genre: "other"
url: "https://github.com/for-real-labs/brickbuilder-ai"
repo: "for-real-labs/brickbuilder-ai"
license: "MIT"
stars: 46
language: "Python"
created: "2026-06-17"
updated: "2026-12-23"
forks: 12
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 340102
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135526046833463707"]
fetched_at: "2026-12-23T04:36:09.757275+00:00"
---

# BrickBuilder AI

## 出来ること

- テキストや画像のプロンプトからLEGOモデルを生成し、組み立てをチェックする。3Dプレビュー、組み立て説明書、パーツ一覧、ダウンロード可能なLDrawファイルを提供し、生成後のモデル変更も依頼できる。

## 目的・背景

- AIエージェントPipを使ったLEGOモデル設計・生成のWebアプリ。クラウド版ではクレジットを購入して利用でき、ローカル版は自分のAPIキーで実行できる。

## 依存関係

- ローカル実行にはNode.js 18以上、Python 3.10以上、Gitが必要。`npm install`で必要な依存関係を導入し、必要に応じて公式LDrawパーツライブラリを`~/ldraw`へダウンロードする。

## 実行条件

- ローカル版は既定でBrickBuilderアカウントなしで起動し、モデルをローカルに保存する。モデル生成ではプロバイダーのAPIキーが必要になる場合があり、GPTモデルはOpenAI、ClaudeモデルはAnthropicのキーを使う。利用プロバイダーによって料金が発生する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上、Python 3.10以上、Gitを用意し、リポジトリで`npm install`、続けて`npm start`を実行する。フロントエンドが表示するローカルURLを開き、必要なAPIキーを設定してモデルを入力し、**Create**を押す。

## 変更履歴

- 2026-12-23: 初回登録
