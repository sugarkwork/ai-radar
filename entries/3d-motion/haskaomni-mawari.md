---
name: "Mawari · 回り"
genre: "3d-motion"
url: "https://github.com/haskaomni/mawari"
repo: "haskaomni/mawari"
license: "MIT"
stars: 98
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 16
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 21867
archived: false
flags: ["unverified"]
risk_notes: "生成動画の品質や各機能の実用性は独立検証していません。API利用条件・料金は接続するリレーやモデルに依存し、READMEだけでは確定できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hiwise_aigc/status/2136635608089108799"]
fetched_at: "2026-12-26T14:50:32.044998+00:00"
---

# Mawari · 回り

## 出来ること

- テキスト、画像、内蔵プリセット、ローカルの360°ターンテーブル動画から、ブラウザー上で回転して確認できるキャラクター表示を作成できます。ステージではドラッグ操作、ズーム、背景切替、アクリルケース表示、PNGスナップショット、360°動画録画に対応するとREADMEに記載されています。フレームを埋め込んだ単一HTMLやZIP形式での書き出しも案内されています。

## 目的・背景

- キャラクターをブラウザーで回転・閲覧・展示できるコレクションとして作成するための、フロントエンド中心のWebアプリです。READMEによると、キャラクターやフレームなどはブラウザーのIndexedDBに保存され、アプリ運営側のバックエンドサーバーはありません。

## 依存関係

- README記載の起動要件はNode.js 18以上とnpmです。APIを使う生成機能では、OpenAI互換リレーのBase URL、APIキー、モデル設定が必要です。内蔵プリセットの閲覧はAPIキーなしで利用できるとREADMEに記載されています。

## 実行条件

- リポジトリを取得後、`npm install`、`npm run dev`を実行し、Viteが表示するローカルURLを開きます。APIリレーをブラウザーから使う場合は、リレー側でCORSを許可する必要があります。

対応言語: README states that the UI localization includes English, Simplified Chinese, and Japanese, with auto-detection and switching.（出典: https://github.com/haskaomni/mawari）
日本語対応: Japanese is supported as a UI localization; README does not establish language support for any prompt-based generation model.（出典: https://github.com/haskaomni/mawari）

## 最短手順

- 1. Node.js 18以上とnpmを用意します。
2. `git clone https://github.com/haskaomni/mawari.git` を実行してリポジトリを取得し、`cd mawari`、`npm install`、`npm run dev`の順に実行します。
3. 表示されたローカルURLを開き、内蔵プリセットを試すか、画像・テキスト・ローカルの360°動画を入力します。
4. 生成機能を使う場合はAPI Relayから互換リレーとモデルを設定します。

## 変更履歴

- 2026-12-26: 初回登録
