---
name: "Jatraa"
genre: "video-gen"
url: "https://github.com/Phantom-Con-Artist/jatraa"
repo: "Phantom-Con-Artist/jatraa"
stars: 56
forks: 7
open_issues: 0
size_kb: 28038
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2138079370749374824"]
fetched_at: "2026-12-30T01:38:11.249962+00:00"
---

# Jatraa

## 出来ること

- MCP対応エージェントと動画のタイムラインを共有し、レイヤーやキーフレームの作成を見ながら人間も編集できる。READMEによると、個別の操作を後続の作業を残したまま取り消せるほか、プレビュー上の範囲を指定して修正を依頼できる。

## 目的・背景

- 作者は、エージェントが作ったアニメーションを人間が確認・調整しやすくするため、両者が同じタイムラインで作業できる環境として説明している。

## 依存関係

- Node.js 24以降が必要。書き出し、クリップ、取り込んだ音声にはFFmpegが必要。初回起動時にElectronとレンダラー用のヘッドレスChromeが取得される。

## 実行条件

- READMEによると、初回取得後はオフラインで動作する。エージェントとの接続にはMCP対応クライアントを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリ内で `npm install`、`npm start` を実行する。エージェントを接続せずに開始画面の「One frame, then the next」を開いて試すこともできる。接続する場合はアプリ内の「Connect an agent」に表示される手順を使う。

## 変更履歴

- 2026-12-30: 初回登録
