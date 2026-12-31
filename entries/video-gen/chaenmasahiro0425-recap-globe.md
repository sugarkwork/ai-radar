---
name: "recap-globe"
genre: "video-gen"
url: "https://github.com/chaenmasahiro0425/recap-globe"
repo: "chaenmasahiro0425/recap-globe"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-30"
updated: "2026-12-31"
forks: 0
open_issues: 1
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 6217
archived: false
flags: ["unverified"]
risk_notes: "速度（M系Macで初回約1分、2回目約20秒）と出力内容はREADME記載の作者報告で、独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/masahirochaen/status/2138414845620031681"]
fetched_at: "2026-12-31T15:05:10.021370+00:00"
---

# recap-globe

## 出来ること

- READMEによると、カレンダー、写真、Googleマップのタイムライン、CSVなどから街と日付を読み取り、地球儀を背景にした1080×1920・60fpsのMP4を作成する。Claude CodeまたはCodexに依頼して作る方法と、AIを使わずCLIまたはブラウザ画面で作る方法がある。

## 目的・背景

- 1年の旅を振り返る縦型動画を作るためのツール。READMEではInstagramリール、TikTok、X向けの出力として紹介されている。

## 依存関係

- README記載：Node.js 20以上、Google Chrome（またはEdge）。エージェント経由の方法はClaude CodeまたはCodexを使用する。

## 実行条件

- パソコンでの利用を推奨。CLIでは `npm run make -- my-trips --lang ja --list` で旅の一覧を確認し、`npm run make -- my-trips --lang ja` で動画を作成する。ブラウザ画面は `npm start` で起動できるほか、README記載のGitHub Pagesからも利用できる。AIなしのブラウザ版ではファイルを画面に読み込ませる。

対応言語: READMEが明示する入力・表示言語は日本語（例：`--lang ja`）。他の対応言語はREADMEから確認できない。（出典: https://github.com/chaenmasahiro0425/recap-globe）
日本語対応: 日本語の旅程指示と出力に対応するとREADMEで案内されている。Claude Code/Codexへの例示指示とCLIの `--lang ja` が記載されている。（出典: https://github.com/chaenmasahiro0425/recap-globe）

## 最短手順

- 1. リポジトリをcloneしてディレクトリへ移動する。2. Claude CodeまたはCodexを起動し、「2026年の旅の動画を作って。拠点は東京。日本語で。」などと依頼する。AIなしの場合は `my-trips` に旅程データを置き、`npm run make -- my-trips --lang ja` を実行する。

## 変更履歴

- 2026-12-31: 初回登録
